New to Zazzles? Read [SETUP.md](SETUP.md).

# Zazzles Remediation Skills

- Installer version `0.1.0-dev`, source commit `2788fc82ddd4a587fc08ca234d8a3938a420f287`
- Full skills in `.agents/skills`
- Linked folders: .claude/skills

[agent-rules.md](agent-rules.md) describes the additions to make to your repository's
agent rules. [config.json](config.json) holds team settings. [manifest.json](manifest.json)
records the installed files and hashes used by verification. Your agent saves specifications
in your repository's spec folder or `specs/` here. Local plans and findings stay in `runs/`.

From a Zazzles checkout, replace `../my-app` with the path to this repository. Update the
install using the same choices or provide new folder flags.

```sh
agent/install/install.sh --target ../my-app --detected --yes
```

Verify the installed files:

```sh
agent/install/install.sh --target ../my-app --verify
```

Preview removal, then repeat without `--dry-run` to confirm interactively.

```sh
agent/install/install.sh --target ../my-app --uninstall --dry-run
```
