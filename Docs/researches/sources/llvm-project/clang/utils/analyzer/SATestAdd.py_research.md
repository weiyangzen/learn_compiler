# Research: sources/llvm-project/clang/utils/analyzer/SATestAdd.py

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/analyzer/SATestAdd.py`
Purpose: adds a new analyzer test project by building its reference results and inserting it into the project map if absent.

Important symbols/configuration:
- `add_new_project(project)` creates `SATestBuild.TestInfo(..., is_reference_build=True)`, runs a `ProjectTester`, then appends to `ProjectMap` unless the name already exists.
- `is_existing_project()` checks uniqueness by project name only.

Dependencies/integration:
- Uses `SATestBuild` for actual build/reference generation and `ProjectMap` for persistence.
- Intended to be driven only through `SATest.py add`.

Risks:
- Existing projects silently regenerate reference output rather than rejecting duplicates.
- Assumes project directory already exists and contains required analyzer scripts/assets.

Study notes:
- This script is minimal glue; the real semantics of “adding” live in the project directory conventions enforced by `SATestBuild`.
