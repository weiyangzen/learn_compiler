# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Hexagon.cpp

Source group: `group-004905-ae111566f0a8`
Grouped report: `Docs/researches/groups/group-004905-ae111566f0a8_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Hexagon.cpp`
- Purpose: implements Hexagon target-feature derivation, assembler/linker command construction, sysroot/library/include resolution, and C/C++ runtime policy.
- Important symbols/config:
  - `getDefaultHvxLength()`, `handleHVXWarnings()`, `handleHVXTargetFeatures()` manage HVX enablement, length, and version-gated floating-point features.
  - `hexagon::getHexagonTargetFeatures()` combines generic feature-group handling, long-calls, HVX flags, and auto-HVX diagnostics.
  - `hexagon::Assembler::ConstructJob()` invokes `llvm-mc` with `--arch=hexagon`, `-mcpu=hexagon<ver>`, optional `-mhvx-ieee-fp`, and small-data `-gpsize`.
  - `constructHexagonLinkArgs()` is the core linker policy engine, with separate musl and non-musl flows, start/end files, `moslib` handling, runtime libs, and LTO/sanitizer/xray integration.
  - `HexagonToolChain` methods resolve effective sysroot, library/include directories, multilibs, compiler-rt path, runtime/unwind/c++ stdlib defaults, and CPU/HVX version parsing.
- Dependencies: `Linux` base toolchain, multilib support, sanitizer/xray helpers, LLVM filesystem/path/VFS utilities.
- Integration role: Hexagon is a heavily customized Linux-derived target where ABI, sysroot, startup files, and HVX tuning are all driver-controlled.
- Risks:
  - Many behaviors depend on fragile directory conventions (`lib/<cpu>/G0/pic`, `picolibc/<triple>`, musl `usr/lib`).
  - HVX feature legality is validated in the driver; unsupported combinations diagnose early, but missed cases would surface as backend failures.
  - Musl and non-musl link paths diverge significantly, increasing maintenance burden.
- Study notes: read in layers: HVX feature logic, then linker construction, then `HexagonToolChain` path/runtime policy; that mirrors how target selection influences the final link line.
