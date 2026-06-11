# Research: sources/libabigail/tests/runtestfedabipkgdiff.py.in

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/runtestfedabipkgdiff.py.in`
- Purpose: regression runner for `fedabipkgdiff`, executed via the offline `mockfedabipkgdiff` wrapper and checked against golden outputs.
- Important symbols/config: `FEDABIPKGDIFF_TEST_SPECS` list covers repo/tag comparisons, explicit RPM paths, arch-qualified NVRs, and `--self-compare`; command always adds `--no-default-suppression --show-identical-binaries --clean-cache`.
- Dependencies: Python stdlib, `diff`, built `tests/mockfedabipkgdiff`, test data tree with package fixtures and expected reports.
- Integration role: high-level acceptance suite for Fedora-package comparison semantics without external Koji/network dependency.
- Risks: result aggregation uses boolean `&=` but no subprocess exit-code validation before diffing; output path naming contains at least one inconsistent “type-suppr” artifact; broad `except:` in output dir creation.
- Study notes: the spec table documents the expected supported argument shapes for `fedabipkgdiff`.
