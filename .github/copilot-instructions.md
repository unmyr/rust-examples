# Commit messages rules
* Use conventional commit messages for all commits. The format is: `<type>(<scope>): <description>`.
* Choose the type by the change's primary purpose, not by whether the changed file is named `docs` or `.github`.
  * Documentation-only content changes use `docs`.
  * Code, behavior, tests, CI/CD automation, project metadata, and AI assistant instructions use their specific types; they do not become `docs` merely because they are written in Markdown.
  * When code changes and accompanying documentation describe the same change, use the code change's type.
* When changing this file, always use `chore(copilot-instructions): <description>` for the commit.
* Use one of these types:
  * `feat`: add or change user-visible behavior or an external specification.
  * `fix`: correct behavior that does not conform to the intended specification.
  * `refactor`: change implementation without changing externally observable behavior.
  * `docs`: change documentation content only.
  * `style`: make formatting or style-only changes without changing behavior.
  * `test`: change tests without changing production behavior.
  * `ci`: change CI/CD automation or build configuration, including build, validation, packaging, release, and deployment steps. Do not use `build` as a type.
  * `chore`: change project or tooling metadata and configuration that does not fit another type, including spelling-check dictionaries. AI assistant instructions and prompts are also `chore`, even when written in Markdown.
* Split unrelated changes into separate commits when practical.
* For the GitHub Pages workflow, use the `pages` scope, e.g. `ci(pages): update site deployment`.
* Keep the subject focused on what changed. Use the commit body to explain why the change was made, especially when the purpose cannot be inferred from the staged diff alone.
