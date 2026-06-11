# Research: sources/llvm-project/clang/test/Driver/modules-driver-malformed-manifest.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-malformed-manifest.cpp`
- Purpose: verifies malformed standard-modules manifests fail with a parse error after discovery.
- Important configuration: fake `libc++.modules.json` contains invalid JSON text in `modules`.
- Dependencies/integration: expects a remark naming the manifest path, then a JSON parse failure with byte/line info.
- Risks/study notes: distinguishes “manifest not found” from “manifest found but invalid”, which matters for diagnostics quality.
