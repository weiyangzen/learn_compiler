# Research: sources/libabigail/tests/test-abicompat.cc

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/test-abicompat.cc`
- Purpose: C++ harness for `abicompat`, comparing an application or ABI dump against one or two library versions and checking both exit status and emitted report.
- Important symbols/config: `InOutSpec` encodes app/lib paths, optional suppressions, CLI options, expected `abidiff_status`, reference/output reports; large `in_out_specs` table includes weak-mode, BTF, XML/ABI inputs, and suppression scenarios.
- Dependencies: `abg-tools-utils.h`, `test-utils.h`, built `tools/abicompat`, external `diff`, compile-time `WITH_BTF`.
- Integration role: canonical acceptance suite for compatibility analysis across many ABI change shapes and input representations.
- Risks: uses `system()` with shell-assembled command strings; checks `WEXITSTATUS(code)` without `WIFEXITED`; spec data includes at least one path with trailing space (`libtest9-fn-changed-v1.so `), which can be brittle.
- Study notes: the table is the real asset here; it maps feature/bug scenarios directly to expected `abicompat` behavior.
