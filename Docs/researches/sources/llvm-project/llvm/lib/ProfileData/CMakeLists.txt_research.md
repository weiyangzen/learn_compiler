# Research: sources/llvm-project/llvm/lib/ProfileData/CMakeLists.txt

Source group: `group-006374-328eb8cc4c6e`
Grouped report: `Docs/researches/groups/group-006374-328eb8cc4c6e_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/CMakeLists.txt`
- Purpose: builds `LLVMProfileData` and conditionally enables OpenCSD-backed ETM trace decoding support.
- Important symbols/configuration: library sources cover instrumented profiles, sample profiles, memprof, context profiles, correlators, writers/readers, and summary builders. OpenCSD controls include `LLVM_ENABLE_OPENCSD`, forced cache var `LLVM_HAVE_OPENCSD`, and minimum version `LLVM_OPENCSD_MIN_VERSION` set to `1.5.4`.
- Dependencies: core link components include `BitstreamReader`, `Core`, `Object`, `Support`, `Demangle`, `Symbolize`, DWARF libs, and `TargetParser`. Optional external deps are `opencsd_c_api`/`opencsd` libraries plus headers.
- Integration role: this is the build-time hub for LLVM’s profile-data subsystem, including optional ETM decoding. The OpenCSD branch defines `HAVE_OPENCSD`, adds include paths, and links external libs when available and new enough.
- Risks: version probing is header-regex-based, so packaging quirks could break detection. `FORCE_ON` hard-fails if the library is missing or too old. The explicit minimum version guards against link/runtime failures from older distros missing required C API symbols.
- Study notes: the main nontrivial logic is the OpenCSD gating. Read that block as a compatibility firewall around `ETMTraceDecoder.cpp`; everything else is standard component-library aggregation.
