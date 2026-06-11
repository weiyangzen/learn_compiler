# Research: sources/llvm-project/clang/test/Driver/modules-driver-manifest-input-args.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-manifest-input-args.cpp`
- Purpose: checks per-entry manifest argument adjustment for standard-library module sources.
- Important symbols/configuration: manifest `local-arguments.system-include-directories` should become `-internal-isystem`; standard-library module cc1 command should also get `-Wno-reserved-module-identifier`.
- Dependencies/integration: only applies to manifest-sourced module inputs, not user source `main.cpp`.
- Risks/study notes: good reference for the policy boundary between standard-library module builds and normal TUs.
