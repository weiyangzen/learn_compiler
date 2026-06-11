# Research: sources/llvm-project/clang/lib/Driver/Driver.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Driver/Driver.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Driver/Driver.cpp/chunk-bcf0b4e4f532-00001-of-00002_research.md` |
| 2 | 262144-302739 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Driver/Driver.cpp/chunk-bcf0b4e4f532-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bcf0b4e4f532-00001-of-00002`

## `sources/llvm-project/clang/lib/Driver/Driver.cpp`

This chunk is the core Clang driver implementation: it parses command-line/config-file arguments, determines target/toolchain state, builds `Action` graphs, lowers them into `Job`s, handles offloading, and executes or prints the resulting compilation. The file is central glue between Clang options, target triples, toolchains, phases, diagnostics, and external tools.

Important visible symbols and flows:

- `Driver::Driver` initializes driver mode, resource/sysroot/config paths, executable name/dir, default linker, VFS fallback, and resource directory.
- `Driver::ParseArgStrings` parses options through `OptTable`, reports missing/unsupported/unknown args, and gives `-Xclang`/`-Xflang` suggestions for cc1/fc1-only options.
- `Driver::BuildCompilation` is the main orchestration path: detect mode, parse CLI, load config files, merge config args, set target/sysroot/resource/temp/offload/LTO/module state, build the default `ToolChain`, translate args, build inputs/actions/jobs, and optionally run the modules driver.
- `Driver::BuildInputs` maps args to typed inputs, honoring `-x`, `/TC`, `/TP`, stdin, extension lookup through `ToolChain`, C++ driver mode promotion, C++20 header-unit handling, HIP stdpar promotion, and existence diagnostics.
- `Driver::BuildActions` converts typed inputs into phase/action pipelines, handles linking/IFS merging, old vs new offload driver selection, HLSL post-processing actions, and special `--print-supported-*` action generation.
- `Driver::BuildJobs` and `BuildJobsForAction*` lower actions to tool commands, with caching by action plus toolchain/arch/offload kind, action collapsing through `ToolSelector`, output naming, time-trace output registration, and offload dependency expansion.
- `Driver::ExecuteCompilation` handles `-fdriver-only`, `-###`, response files, command execution, cleanup, and abnormal failure diagnostics.
- `Driver::HandleImmediateArgs` implements immediate queries such as `--version`, `-dumpmachine`, resource/runtime/search-dir printing, diagnostic listings, multilib info, target listings, autocompletion, and SSAF listing options.

Visible configuration and environment hooks include `DEFAULT_SYSROOT`, `CLANG_CONFIG_FILE_SYSTEM_DIR`, `CLANG_CONFIG_FILE_USER_DIR`, `HOST_LINK_VERSION`, `CLANG_NO_DEFAULT_CONFIG`, `CLANG_CONFIG_PATH`, `COMPILER_PATH`, `OBJECT_MODE`, `CLANG_TOOLCHAIN_PROGRAM_TIMEOUT`, and crash-diagnostic env/path handling. Config files are searched by user/system/install dirs, default triple/mode names, explicit `--config`, and z/OS customization files. Config args are split into head and `$`-prefixed tail args, with tail args applied only for link inputs.

Dependencies are broad and driver-specific: almost every platform `ToolChain`, Clang driver action/job/type/phase APIs, option parsing, diagnostics, sanitizer/module support, target-ID/offload arch utilities, LLVM `Triple`, VFS/filesystem/process/path/JSON/MD5/Regex helpers, target registry, and RISCV ISA parsing. This chunk also includes project-specific SSAF hooks through `SerializationFormatRegistry`, `ExtractorRegistry`, and `SSAFForceLinker`, exposed by `--ssaf-list-extractors` and `--ssaf-list-formats`.

Target/toolchain logic is concentrated in `computeTargetTriple`, `setZosTargetVersion`, `parseLTOMode`, `setLTOMode`, and `getOpenMPRuntime`. The target computation handles explicit `--target`, Darwin `-arch`, endian flags, AIX `OBJECT_MODE`, UEFI validation, `-m32/-m64/-mx32/-m16`, z/OS target releases, Intel MCU mode, MIPS ABI rewriting, and RISC-V arch-width adjustment. This is ABI-sensitive code: small changes can alter object format, environment, library search, multilib selection, or downstream tool choice.

Offloading is a major integration area. `CreateOffloadingDeviceToolChains`, `inferOffloadToolchains`, `getSystemOffloadArchs`, `getOffloadArchs`, and `BuildOffloadingActions` infer CUDA/HIP/OpenMP/SYCL device triples and architectures, validate arch strings, synthesize `-Xarch_` dispatch args, create device toolchains, and build host/device dependency actions. The classic path uses `OffloadingActionBuilder` with `CudaActionBuilder` and `HIPActionBuilder`; the new path uses `BuildOffloadingActions` and linker-wrapper/packager actions. HIP handling is especially complex: RDC vs non-RDC, device-only, SPIR-V backend cases, relocatable output, bundling, fat binaries, and the visible helper `shouldBundleHIPAsmWithNewDriver` for HIP AMDGCN non-RDC `-S` assembly bundling.

Risks and sharp edges:

- This file owns many global driver side effects; `Driver` mutable state such as `TargetTriple`, `Dir`, config options, `CUIDOpts`, offload mode, LTO mode, and diagnostic flags affects later phases.
- Several code paths depend on option claim state; adding or moving option handling can create unused-argument warnings or suppress real diagnostics.
- Config-file arg copying in `appendOneArg` manually transfers value ownership and aliases, so memory ownership mistakes would be subtle.
- Target triple rewriting is ABI-critical and target-specific; regressions may appear only for narrow triples or env combinations.
- Offload action construction has many mode/product combinations. CUDA/HIP/OpenMP/SYCL mixing is rejected, but old/new driver behavior differs and device-only cases frequently return `TY_Nothing`.
- Output naming is collision-prone when multiple archs, offload prefixes, `/Fo`, `/Fa`, `-o`, modules, temp files, and response files interact.
- External tool discovery/execution (`offload-arch`, linker-wrapper, lld reproduce path) depends on environment, driver dir, VFS/real filesystem behavior, and timeout settings.

Study notes:

- Read this file as a pipeline: raw argv/config → `InputArgList` → `DerivedArgList` → target/toolchain → typed `Inputs` → `Actions` → `Jobs` → execution.
- For a new driver option, identify where it must be parsed, claimed, translated, diagnosed, and passed to tools; those are often different functions.
- For ABI/toolchain changes, start at `computeTargetTriple`, then inspect `getToolChain`, multilib macro injection, `BuildInputs`, and output/action phase choices.
- For offload changes, compare the classic `OffloadingActionBuilder` path with the new `BuildOffloadingActions` path; they must preserve equivalent visible outputs for many flag combinations.
- This chunk ends inside `GetNamedOutputPath`, so later output-path behavior is not visible here.

### Chunk 2: `chunk-bcf0b4e4f532-00002-of-00002`

## `sources/llvm-project/clang/lib/Driver/Driver.cpp`

This chunk covers Clang driver output naming, file/program lookup, toolchain selection, driver-mode behavior, response-file expansion, release-version parsing, and command-line override editing. It sits in the driver layer that maps user-facing compiler invocations into actions, tools, paths, and derived filenames.

Important symbols and behavior:

- Output path logic handles temporary files, saved temps, module output, PCH, dsymutil/verify actions, CL-style `/Fo`, `/Fe`, `/o`, offloading prefixes, multi-arch suffixes, HIP/OpenMP AMDGPU bitcode temp naming, and Darwin deterministic temporary directories.
- `Driver::GetFilePath` searches `PrefixDirs`, `ResourceDir`, compiler-rt path, Flang intrinsic module dirs, driver-relative paths, toolchain library/file paths, and resource-relative fallbacks.
- `Driver::GetProgramPath` resolves executable tools using target-prefixed names, `-B` prefix behavior, toolchain program paths, and system `PATH`.
- `Driver::GetStdModuleManifestPath` locates `libc++.modules.json` or `libstdc++.modules.json` beside discovered standard library archives/shared objects unless `-nostdlib` is present.
- `Driver::getOffloadToolChain` creates offload-specific toolchains for CUDA, HIP AMD, OpenMP AMDGPU, SYCL, HIP SPIR-V, OpenMP SPIR-V, and CUDA-on-SPIR targets where applicable.
- `Driver::getToolChain` is the central target-to-toolchain dispatch table, selecting concrete toolchains by OS, environment, architecture, binary format, and selected options such as `-fuse-ld=`.
- `ShouldUseClangCompiler` and `ShouldUseFlangCompiler` gate whether an action/input pair should be handled by the integrated compiler frontend.
- `GetReleaseVersion` parses dotted numeric versions into fixed components.
- `getOptionVisibilityMask`, `getExecutableForDriverMode`, `getDriverMode`, and `IsClangCL` manage mode-specific option surfaces and executable naming.
- `driver::expandResponseFiles` expands `@response` files with GNU or Windows tokenization depending on CL mode and `--rsp-quoting=`, optionally preserving EOL sentinels for `/LINK`.
- `applyOverrideOptions` and `applyOneOverrideOption` implement environment-driven command-line rewrites with add, delete, substitution, optimization-level replacement, and quieting syntax.

Dependencies visible in the chunk include LLVM support APIs for paths, filesystems, triples, regex, option parsing, response-file expansion, virtual filesystems, allocators, and small string/vector containers. It also depends heavily on Clang driver types: `Compilation`, `ToolChain`, `JobAction` subclasses, `Action::OffloadKind`, `types::*`, `options::*`, and concrete `toolchains::*` implementations.

Integration role: this code is glue between command-line arguments, target triples, driver actions, filesystem layout, and concrete backend/tool invocations. It decides which files are produced, where transient and final artifacts live, which compiler/toolchain owns each action, and how invocation syntax differs across GCC-like, MSVC-like, Flang, and DXC modes.

Risks and edge cases:

- Output naming is dense and option-sensitive; interactions among `-save-temps`, `-emit-llvm`, offloading, multi-arch builds, CL mode, and explicit output flags can easily collide or overwrite unless tests cover exact combinations.
- `GetFilePath`/`GetProgramPath` search order is ABI/toolchain-sensitive; changing order can silently select different runtimes, module manifests, or external tools.
- `getToolChain` is a large dispatch matrix. New targets or environments must be inserted carefully to avoid falling through to generic toolchains.
- Response-file parsing depends on driver mode before normal argument parsing is available, so `--driver-mode=cl`, `clang-cl`, `-cc1`, and `/LINK` handling are especially fragile.
- `applyOneOverrideOption` directly mutates argv and uses regex substitution over raw argument strings; malformed override syntax or EOL sentinels can produce surprising command lines.

Study notes:

- Treat this chunk as driver policy, not frontend compilation logic.
- Follow the path from `JobAction` type plus arguments to output filename to understand artifact naming.
- Follow `llvm::Triple` OS/env/arch dispatch to understand platform-specific toolchain selection.
- For tests, look for driver tests asserting exact command lines and output names; small changes here often require precise `FileCheck` updates.
- For ABI/binary-tooling relevance, focus on standard library/module manifest discovery, compiler-rt lookup, executable tool resolution, offload toolchain selection, and final object/image naming.
