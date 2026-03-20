---
name: git-commit-helper
description: Use when writing git commit messages following conventional commits format
---

# Git Commit Helper

Helps you write clear, structured git commit messages following the Conventional Commits specification.

## Format

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

## Types

| Type | Description |
|------|-------------|
| feat | A new feature |
| fix | A bug fix |
| docs | Documentation only changes |
| style | Formatting, missing semicolons, etc |
| refactor | Code change that neither fixes a bug nor adds a feature |
| test | Adding missing tests |
| chore | Changes to build process or auxiliary tools |

## Examples

```
feat(auth): add OAuth2 login support

Implements Google and GitHub OAuth2 providers with
automatic token refresh.

Closes #123
```

```
fix(api): handle null response from payment gateway

Added null check before accessing response.data to prevent
TypeError in production.
```

## Usage

When the user asks to commit, analyze the staged changes with `git diff --cached` and suggest a commit message following the format above.
