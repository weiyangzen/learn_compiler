# Research: sources/libbpf/scripts/build-fuzzers.sh

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/scripts/build-fuzzers.sh`
Purpose: build automation for libbpf fuzzing, including sanitizer setup, local `elfutils/libelf` bootstrap, static libbpf build, and final fuzzer binary link.

Important symbols/configuration: environment-controlled knobs `SANITIZER`, `CC/CFLAGS`, `CXX/CXXFLAGS`, `OUT`, `LIB_FUZZING_ENGINE`, `SKIP_LIBELF_REBUILD`. The script special-cases MSan (`-U_FORTIFY_SOURCE`) and UBSan alignment checks, clones `elfutils`, checks out pinned commit `67a187d4c1790058fc7fd218317851cb68bb087c`, patches `configure.ac`, builds `libelf`, then builds `src/libbpf.a` and links `fuzz/bpf-object-fuzzer`.

Dependencies/integration: requires git, autotools, make, clang toolchain, static zlib, and internet access for `elfutils`. It integrates with OSS-Fuzz/CIFuzz style environments via sanitizer flags and seed corpus copying.

Risks/study notes: it mutates and rebuilds a vendored `elfutils` checkout in-place, so reproducibility depends on that external git commit remaining available. The static link line assumes `-l:libz.a` availability, which is environment-sensitive.
