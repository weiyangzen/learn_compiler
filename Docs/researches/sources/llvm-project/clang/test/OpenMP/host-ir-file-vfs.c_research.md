# Research: sources/llvm-project/clang/test/OpenMP/host-ir-file-vfs.c

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/host-ir-file-vfs.c`
Purpose: regression that `-fopenmp-host-ir-file-path` respects VFS overlays.

Important symbols/configuration: uses `split-file` to create `host.c`, `device.c`, and `vfs.json.in`; rewrites the overlay to map `%t/virtual/host.bc` to the real `%t/host.bc`; then compiles device code with `-fopenmp-is-target-device` and `-ivfsoverlay`. `expected-no-diagnostics` is the success criterion.

Dependencies/integration role: targets Clang driver/frontend file lookup for host IR import in offload builds, specifically through the virtual filesystem layer.

Risks/study notes: minimal source content by design; the test is about path resolution, not IR semantics. If it fails, likely causes are VFS handling, host-IR loading, or offload path plumbing rather than OpenMP semantics.
