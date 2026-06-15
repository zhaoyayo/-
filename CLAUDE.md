# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## Current state of the repository

> **This repository is currently a blank slate.** As of the latest commit it
> contains only this file and a placeholder `README.md` (`# -`). There is no
> source code, build system, dependency manifest, test suite, or CI
> configuration yet.

Because there is nothing to describe yet, most of the sections below are
**placeholders**. When real code is introduced, update this file to replace the
placeholders with accurate, specific information. Do **not** document structure,
commands, or conventions that do not actually exist in the repo — keep this file
truthful to the code that is present.

## Repository facts

- **Remote:** `zhaoyayo/-` (GitHub)
- **Default branch:** `master`
- **Layout:** flat — `README.md` and `CLAUDE.md` at the root.

## Codebase structure

_Nothing to document yet._ When code is added, describe the top-level directory
layout here (e.g. where source, tests, and configuration live) and the purpose
of each major directory or module.

## Development workflows

No toolchain has been chosen yet, so there are no build, run, lint, or test
commands. Once the project picks a language/stack, record the exact commands
here, for example:

- **Install dependencies:** _TBD_
- **Build:** _TBD_
- **Run locally:** _TBD_
- **Lint / format:** _TBD_
- **Test:** _TBD_

Prefer documenting commands that you have actually run successfully in the repo.

## Git conventions

- Make changes on a feature branch, not directly on `master`.
- Use clear, descriptive, imperative commit messages (e.g. "Add user model",
  not "stuff").
- Push with `git push -u origin <branch-name>`.
- **Do not open a pull request unless explicitly asked.**
- Keep the working tree clean — commit or stash before switching tasks.

## Conventions for keeping this file accurate

- Treat CLAUDE.md as living documentation: update it in the same change that
  introduces new structure, tooling, or workflows.
- Verify commands and paths before adding them — only document what exists.
- Remove placeholders as soon as real content replaces them.
