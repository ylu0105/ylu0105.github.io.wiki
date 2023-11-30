GitHub CLI
```shell
$json= gh api -H "Accept: application/vnd.github+json" -H "X-GitHub-Api-Version: 2022-11-28" /repos/ylu0105/ylu0105.github.io/deployments
$jsonArray = $json | ConvertFrom-Json
$ids = $jsonArray | Select-Object -ExpandProperty id
$ids
  
foreach ($id in $ids) {
  # Avoid deleting activated deployments
  if (-not ($id -eq 1198724694)) 
  {
	gh api --method DELETE -H "Accept: application/vnd.github+json" -H "X-GitHub-Api-Version: 2022-11-28"  /repos/ylu0105/ylu0105.github.io/deployments/$id
  }
}
```