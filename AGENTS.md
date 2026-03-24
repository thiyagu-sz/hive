# Repository Guidelines

## Project Structure & Module Organization
- **core/**: Core Python framework (runtime, graph executor, protocols). Manages dependencies via `uv` in `core/pyproject.toml`.
- **tools/**: MCP Tools Package providing agent capabilities.
- **examples/**: Contains agent recipes and templates for common use cases.
- **docs/**: Comprehensive documentation including architecture, setup, and guides.
- **scripts/**: TypeScript-based build and utility scripts (run via `bun`).

## Build, Test, and Development Commands
- **./quickstart.sh**: Recommended initial setup for the development environment.
- **make lint**: Runs `ruff` linter and formatter with auto-fixes on `core/` and `tools/`.
- **make check**: Runs `ruff` lint and format checks without modifying files (CI-safe).
- **make format**: Applies `ruff` formatting to Python source files.
- **make test**: Runs core framework tests using `pytest` within the `core/` directory.
- **npm run test:duplicates**: Runs TypeScript tests for utility scripts using `bun`.
- **make install-hooks**: Installs pre-commit hooks for automated checks.

## Coding Style & Naming Conventions
- **Python Version**: 3.11+ is required for all new code.
- **Linter & Formatter**: Enforced by `ruff` with a 100-character line length limit.
- **Strings**: Use double quotes for string literals.
- **Type Hints**: Mandatory for all function signatures; use `from __future__ import annotations`.
- **Imports**: Sorted via `ruff` (`isort` rules): stdlib, third-party, first-party (`framework`), local.
- **Patterns**: Prefer comprehensions over `map`/`filter`.

## Testing Guidelines
- **Framework**: Use `pytest` for Python tests and `bun test` for TypeScript scripts.
- **Agent Testing**: When testing agents in `examples/`, set `PYTHONPATH=examples` to ensure correct resolution.
- **Validation**: CI validates that all agent configurations (`agent.json`) are well-formed.

## Commit & Pull Request Guidelines
- **Conventions**: Follow [Conventional Commits](https://www.conventionalcommits.org/) (e.g., `feat(auth):`, `fix(api):`).
- **Assignment**: Claim and be assigned an issue before starting work on a PR.
- **Checklist**: Ensure `make check` and `make test` pass before submission.
- **PR Titles**: Must match commit conventions for consistency.
