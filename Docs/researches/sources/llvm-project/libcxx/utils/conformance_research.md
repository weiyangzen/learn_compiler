# Research: sources/llvm-project/libcxx/utils/conformance

## Purpose

This Python utility manages libc++ standards conformance tracking data across two representations: CSV status files and the GitHub "Libc++ Standards Conformance" project. It can validate CSV rows, synchronize CSV status data from GitHub issue/project data, create CSV rows from tracked GitHub issues, find issues not linked to the project, link issues into the project, create tracking issues from CSV rows, and download the project data as JSON.

The script is intended as an operator tool rather than a library. Its command surface is built with Click and its state-changing operations shell out to the GitHub CLI.

## Important APIs and Data Structures

- `PaperStatus` models the implementation state of a paper or issue. It defines five statuses: `TODO`, `IN_PROGRESS`, `PARTIAL`, `DONE`, and `NOTHING_TO_DO`. It can parse CSV status cells with `from_csv_entry`, parse GitHub project status strings with `from_github_issue`, format CSV status cells with `to_csv_entry`, and map statuses to GitHub project single-select option IDs with `to_project_single_select_option`.
- `PaperInfo` stores a normalized conformance item: `paper_number`, `paper_name`, `status`, optional meeting, first released version, GitHub issue number, notes, and original source object. `from_csv_row` parses rows from status CSV files. `from_github_issue` parses GitHub project item JSON. `for_printing` emits the seven-column CSV/RST representation used by libc++ status pages.
- `ConformanceProject` wraps JSON returned by `gh project item-list`. `query` downloads current project data, `load_from` reads cached JSON, `save` writes it, `papers` converts project items into `PaperInfo`, and `tracks` checks whether a paper number is already represented.
- `extract_between_markers` extracts sections such as `BEGIN-RST-NOTES` / `END-RST-NOTES` from GitHub issue bodies.
- `rst_to_markdown` and `markdown_to_rst` provide narrow, single-line markup conversion for titles and CSV output.
- `merge` combines one CSV-derived `PaperInfo` with one GitHub-derived `PaperInfo`, generally allowing GitHub to advance a status but preserving CSV status when GitHub is only `In Progress` and the CSV is still TODO.
- `sync_csv`, `load_csv`, and `write_csv` implement CSV synchronization and serialization.
- Click command groups expose `github` and `csv` subcommands from the `main` entrypoint.

## Control Flow

At startup, `main()` registers a Click command tree. The `github` group contains `find-unlinked`, `link`, `create`, and `download`. The `csv` group contains `validate`, `synchronize`, and `create`.

For CSV validation, `csv_validate` reads each CSV file, skips the header and separator rows, and calls `PaperInfo.from_csv_row`. Parsing failures surface as exceptions, making malformed rows visible to the caller.

For CSV synchronization, `csv_synchronize` loads GitHub project data either from live `gh project item-list` output or a cached JSON file. It then calls `sync_csv` for each input CSV. `sync_csv` preserves the header and separator rows, parses each real row into `PaperInfo`, finds matching GitHub project papers by `paper_number`, validates one-to-one tracking issue expectations, and writes either the original row or the merged `PaperInfo.for_printing()` tuple.

For GitHub issue creation, `github_create` loads project data, iterates all non-header CSV rows from the provided files, skips papers already tracked, warns about rows that claim missing tracking issues, prompts the operator, creates GitHub issues via `gh issue create`, and links the created issue into the conformance project through `link_github_issue`.

For direct issue linking, `github_link` maps the optional textual status argument to `PaperStatus`, then calls `link_github_issue` for each provided issue identifier. `link_github_issue` resolves the issue URL, adds the project item, and optionally sets the project fields for meeting and status.

For CSV creation from issues, `csv_create` resolves each provided issue identifier to a number with `gh issue view`, finds the matching `PaperInfo` in loaded project data, sorts generated rows, and writes CSV output.

## Dependencies

- Python standard library modules: `copy`, `csv`, `json`, `logging`, `re`, `subprocess`, and typing helpers.
- Third-party Python dependency: `click`.
- External command dependency: GitHub CLI executable `gh`, used for issue lookup, issue listing, issue creation, project item listing, project item addition, and project item edits.
- Runtime data dependency: the GitHub project and field IDs embedded as constants: `LIBCXX_CONFORMANCE_PROJECT`, `LIBCXX_CONFORMANCE_PROJECT_ID`, `LIBCXX_CONFORMANCE_MEETING_VOTED_ID`, and `LIBCXX_CONFORMANCE_STATUS_ID`.
- Format dependencies: libc++ conformance CSV rows are expected to have the seven fields consumed by `PaperInfo.from_csv_row`, and GitHub project JSON items are expected to expose title, content, number, optional status, optional meeting field, and issue body.

## Integration Points

- GitHub Issues in `llvm/llvm-project` are used as tracking records for WG21 papers and LWG issues. Issue titles must include a parseable prefix such as `PnnnnRx:`, `Nxxxxx:`, or `LWGxxxxx:`.
- The GitHub project "libc++ Standards Conformance" is the synchronization source for status, meeting, and issue association metadata.
- libc++ CSV status pages are read and generated through `load_csv`, `write_csv`, and `PaperInfo.for_printing`; the output intentionally uses RST-style links for paper and issue references.
- GitHub issue bodies can carry CSV/RST notes delimited by `BEGIN-RST-NOTES` and `END-RST-NOTES`, which are copied into the generated CSV notes column.
- The `--load-github-from` option on several commands supports offline or rate-limit-friendly workflows by using previously downloaded project JSON.

## Risks

- `extract_between_markers` raises `ArgumentError`, but this name is not imported or defined in the file. If a begin marker is present without an end marker, that path will raise `NameError` instead of the intended error.
- Status and project field mappings are hard-coded to GitHub project option IDs. Any project reconfiguration can silently break status edits until the constants are updated.
- `PaperStatus.__eq__` assumes `other` has `_status`; comparing with unrelated objects can raise instead of returning `False`.
- `github_create` is partly interactive and invokes live GitHub mutations. It relies on manual `y` confirmation per issue, which reduces accidental writes but also makes it unsuitable for unattended use.
- Matching is based on parsed paper numbers. Duplicate project entries or inconsistent title prefixes produce warnings or hard failures, depending on the path.
- `sync_csv` intentionally does not downgrade implemented CSV statuses based on GitHub. That protects release-facing status pages but can preserve stale CSV data if GitHub is intentionally corrected backward.
- The markup conversion helpers are explicitly best-effort and single-line. Complex RST or Markdown syntax in paper names or notes may not round-trip cleanly.

## Test/Build Signals

- The file is an executable Python script with `#!/usr/bin/env python3`; it is not a compiled build artifact.
- Local syntax/import health can be checked with Python compilation, but command execution requires `click` and, for GitHub-backed commands, a configured `gh` CLI with suitable permissions.
- Useful non-mutating smoke checks include `conformance --help`, `conformance csv validate <csv>`, and commands using `--load-github-from` with cached project JSON.
- The most important behavioral signals are CSV parse success, stable warning output for unmatched or duplicate tracking issues, and generated CSV rows preserving the expected seven-column format.
- Mutating GitHub paths should be tested carefully against known issue IDs or cached JSON where possible, because `github link` and accepted `github create` prompts modify live GitHub project state.
