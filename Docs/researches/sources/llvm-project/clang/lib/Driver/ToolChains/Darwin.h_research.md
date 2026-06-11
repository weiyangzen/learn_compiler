# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Darwin.h

Source group: `group-004903-6b3b5898a43b`
Grouped report: `Docs/researches/groups/group-004903-6b3b5898a43b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Darwin.h`
- Purpose: declares the Darwin/Mach-O toolchain class hierarchy and the public/private extension points used by the driver implementation.
- Important symbols/config:
  - `tools::darwin::{MachOTool, Assembler, Linker, StaticLibTool, Lipo, Dsymutil, VerifyDebug}` declare Darwin-specific tool wrappers.
  - `toolchains::MachO` is the non-Apple Mach-O base with runtime-link hooks, linker-version cache, tool builders, Mach-O arch naming, default PIC/unwind/runtime behavior.
  - `AppleMachO` adds Apple SDK/sysroot/include/C++ stdlib/CUDA/HIP/SYCL integration.
  - `Darwin` adds mutable target state: `TargetPlatform`, `TargetEnvironment`, `TargetVersion`, `OSTargetVersion`, `SDKInfo`, `TargetVariantTriple`.
  - `DarwinClang` specializes Darwin for Clang defaults: sanitizer/runtime libs, ARC support, debug defaults, platform-prefix behavior.
- Dependencies visible here:
  - `DarwinSDKInfo`, `LangOptions`, lazy detector wrappers for CUDA/ROCm/SYCL, `XRayArgs`, `ToolChain`/`Tool`.
- Integration role:
  - Encodes the inheritance split between generic Mach-O behavior, Apple-specific sysroot/include behavior, and Darwin platform policy.
  - Exposes overridable hooks used by the driver pipeline: system include discovery, runtime library selection, start object files, platform-version emission, target option injection.
- Risks:
  - The API exposes mutable target state on otherwise shared toolchain objects; misuse before `AddDeploymentTarget` or without `ensureTargetInitialized()` can produce invalid assumptions.
  - Several helpers assert target initialization, so callers must respect sequencing.
  - `MachO::isTargetIOSBased()` in this header returns `false`; the real behavior is expected through `Darwin`, so static dispatch/mis-casts would be hazardous.
- Study notes:
  - Use this header to understand which logic is intended to live in base Mach-O vs AppleMachO vs Darwin vs DarwinClang.
  - `setTarget()` is the key state mutation point; Mac Catalyst handling is encoded directly there.
