# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp/chunk-d694cc06e363-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp/chunk-d694cc06e363-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp/chunk-d694cc06e363-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp/chunk-d694cc06e363-00004-of-00005_research.md` |
| 5 | 1048576-1128325 | `Docs/researches/chunks/sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp/chunk-d694cc06e363-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d694cc06e363-00001-of-00005`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp`

**Purpose:** This is a Clang OpenMP codegen regression test for `#pragma omp target teams distribute parallel for` with multiple scheduling forms. It checks host LLVM IR generation, outlined offload entry functions, teams/parallel loop runtime calls, and behavior differences across OpenMP 4.5 vs default OpenMP mode and 64-bit PowerPC vs 32-bit i386 triples.

**Visible test configuration:** The file uses `RUN:` lines invoking `%clang_cc1` with `-fopenmp`, `-fopenmp-version=45`, `-fopenmp-simd`, `-fopenmp-targets=...`, PCH generation/inclusion, and `FileCheck` prefixes `CHECK1`, `CHECK3`, `CHECK5`, `CHECK7`, plus later CK2 prefixes. `-fopenmp-simd` runs assert `--implicit-check-not="{{__kmpc|__tgt}}"`, verifying SIMD-only mode emits no OpenMP runtime/offload calls.

**Important source symbols:** Under `CK1`, template struct `SS<T, X, Y>` contains `T a[X]`, `float b`, and `int foo()`. `foo()` executes five target teams distribute parallel loops over `i < X`: no explicit schedule, `schedule(static)`, `schedule(static, X/2)`, `schedule(dynamic)`, and `schedule(dynamic, X/2)`. `teams_template_struct()` instantiates `SS<int, 123, 456>` and calls `foo()`. Under `CK2`, visible code defines `template <typename T, int n> int tmain(T argc)` and `main`, using VLA-like local arrays and analogous OpenMP schedule/dist_schedule forms with runtime chunk variable `m`.

**Generated IR being checked:** The visible checks validate calls to `__tgt_target_kernel` with `__tgt_kernel_arguments`, offload base/ptr/mapper arrays, generated `__omp_offloading_...region_id` symbols, and host fallback blocks `omp_offload.failed` that call the outlined target function directly. Device/outlined regions call `__kmpc_fork_teams`, then nested `__kmpc_fork_call` for the parallel portion. Static schedules use `__kmpc_for_static_init_4`/`__kmpc_for_static_fini`; dynamic schedules use `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit`.

**ABI/codegen details:** The checks intentionally distinguish 64-bit and 32-bit lowering. PowerPC paths use 8-byte pointer alignment and pass previous distribute bounds as `i64`, truncating to `i32` inside outlined functions. i386 paths use 4-byte pointer alignment and pass previous bounds as `i32`. The instantiated array size `123` appears in trip counts and kernel argument fields; `SS<int,123,456>` is checked as `dereferenceable(496)`.

**OpenMP-version-sensitive behavior:** For dynamic scheduling, OpenMP 4.5 checks show schedule kind constants such as `35`, while default OpenMP-mode checks in the visible `CHECK5` section use `1073741859` for dynamic dispatch initialization, indicating the test is sensitive to runtime schedule modifier encoding across OpenMP versions.

**Dependencies and integration role:** This file depends on LLVM lit-style test execution, `%clang_cc1`, FileCheck, Clang OpenMP frontend/codegen, OpenMP device offload lowering, and generated check maintenance via `utils/update_cc_test_checks.py`. It integrates as a regression test guarding IR-level contracts for combined `target teams distribute parallel for` lowering, template instantiation, PCH reuse, target fallback, runtime scheduling calls, and 32/64-bit ABI differences.

**Risks and maintenance notes:** The FileCheck body is large and brittle because it matches exact IR structure, alignments, runtime schedule constants, outlined function signatures, and line-derived offload names. Changes in LLVM IR canonicalization, OpenMP runtime ABI constants, loop metadata, opaque pointer formatting, or source line numbers can require regenerating checks. The autogenerated note and replacement regexes are important for keeping volatile offload names stable.

**Study notes:** Read the small source sections first, then map each pragma to its generated offload call and outlined function trio: host `__tgt_target_kernel`, teams outlined function, and nested parallel-for outlined function. Pay special attention to how static vs dynamic schedules switch runtime APIs, and how `schedule(static, X/2)`/`schedule(dynamic, X/2)` become chunk values such as `61` for `X=123`. The chunk ends mid-`CHECK7`, so later checks and complete CK2 expectations are not visible here.

### Chunk 2: `chunk-d694cc06e363-00002-of-00005`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp`

This chunk is FileCheck coverage for Clang OpenMP offload codegen, specifically `target teams distribute parallel for` with several schedule forms. It validates emitted LLVM IR for host-side kernel launches, fallback execution paths, outlined target regions, teams outlining, nested parallel outlining, loop bounds, and OpenMP runtime scheduling calls.

Important visible symbols include generated offload entry points such as `__omp_offloading_...__ZN2SSIiLi123ELx456EE3fooEv_l36`, `_l40`, `_l44`, `_l49`, `_l54`, `main_l139`, `main_l143`, `main_l147`, `main_l151`, `main_l155`, and template instantiation `_Z5tmainIiLi10EEiT_`. These functions repeatedly lower to `__kmpc_fork_teams` for teams regions and `__kmpc_fork_call` for nested parallel regions. Static schedules are checked through `__kmpc_for_static_init_4` / `__kmpc_for_static_fini`; dynamic/dispatched schedules are checked through `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit`.

The host launch path is ABI-sensitive. It constructs `__tgt_kernel_arguments` with fields populated by `getelementptr`: field `0` stores `4`, field `1` stores the argument count, fields `2`-`5` store base pointers, pointers, sizes, and maptypes, fields `6`-`7` are null, field `8` stores the trip count, field `9` stores `0`, fields `10`-`11` store zeroed `[3 x i32]`, and field `12` stores `0`. Launches call `__tgt_target_kernel`; nonzero return branches to `omp_offload.failed*` and invokes the outlined target function directly as a host fallback.

The chunk covers both fixed-size and VLA array mapping. `main` allocates a VLA with `llvm.stacksave` / `llvm.stackrestore`, computes dynamic byte sizes with `mul nuw i64 ..., 4`, copies static offload size arrays with `llvm.memcpy`, and maps scalar loop bounds plus array pointers through `DOTOFFLOAD_BASEPTRS`, `DOTOFFLOAD_PTRS`, `DOTOFFLOAD_MAPPERS`, and `DOTOFFLOAD_SIZES`. The templated `tmain<int,10>` path uses a fixed `[10 x i32]` array and simpler fixed trip count `10`.

Schedule behavior is the core assertion. Static combined/distributed loops clamp upper bounds against `9`, `122`, or captured `N - 1`, then store zeros into `a[i]` / `A[i]`. Some schedules use static init constants such as `92`, `34`, `33`, and `91`; dispatched schedules use `35` or `1073741859` and attach `!llvm.access.group` plus `!llvm.loop` metadata to inner-loop memory operations. Those numeric schedule flags are fragile but intentional ABI/codegen checks.

Dependencies are Clang OpenMP codegen, LLVM IR formatting, FileCheck variable capture syntax, OpenMP runtime ABI names, libomptarget launch ABI, and target data model differences. `CHECK7`, `CHECK13`, and `CHECK15` show different pointer widths/alignments and function signatures, so this file also guards cross-target IR differences.

Risks: this test is highly sensitive to harmless IR reshaping, temporary numbering, alignment changes, runtime ABI updates, schedule enum changes, and metadata placement. Study it by following one offload region end to end: host `__tgt_target_kernel` setup, fallback call, target wrapper, `fork_teams`, outer distribute schedule, nested parallel `fork_call`, inner loop schedule, then array store.

### Chunk 3: `chunk-d694cc06e363-00003-of-00005`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp`

This chunk is a `FileCheck`-driven LLVM IR regression slice for Clang OpenMP offload codegen. The visible checks validate how host code packages target-launch arguments and how device entrypoints lower `target teams distribute parallel for` regions into `teams` plus nested worker loops, with both direct device launch and host fallback paths.

Purpose and visible coverage:
- Verifies host-side packing for multiple offload regions via `__tgt_target_kernel`, using `[[STRUCT___TGT_KERNEL_ARGUMENTS]]`, `DOTOFFLOAD_BASEPTRS`, `DOTOFFLOAD_PTRS`, `DOTOFFLOAD_MAPPERS`, `DOTOFFLOAD_SIZES`, and per-region `@.offload_maptypes*` / `@.offload_sizes*`.
- Checks fallback control flow: each `__tgt_target_kernel` call branches to `omp_offload.failed*` and directly calls the outlined host implementation if launch fails.
- Covers both VLA-backed offload (`main`, lines `l139/l143/l147/l151/l155`) and fixed-size array/template cases (`_Z5tmainIiLi10EEiT_`, lines `l112/l116/l120/l124/l128`).
- Confirms nested outlining structure: top-level offload entrypoint, `teams` outlined function via `__kmpc_fork_teams`, then inner parallel work via `__kmpc_fork_call`.

Important symbols and lowering patterns:
- Offload runtime: `__tgt_target_kernel` and region symbols like `@..._main_l139.region_id`.
- OpenMP runtime: `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, `__kmpc_dispatch_deinit`.
- LLVM intrinsics: `llvm.stacksave`, `llvm.stackrestore`, `llvm.memcpy`.
- Captured-loop math is explicit and repeated: `sub`, `sdiv`, `sub 1`, then `add 1` to derive trip counts and `num_iterations` for kernel args.
- Extra captured scalar state appears as `DOTCAPTURE_EXPR_*` / `DOTCAPTURE_EXPR__CASTED*`; visible regions `l147` and `l155` add a fifth mapped/captured argument compared with `l139/l143/l151`.

Scheduling behavior visible in the IR:
- Some outlined loops use `__kmpc_for_static_init_4`, showing static schedule lowering.
- Other outlined loops use `__kmpc_dispatch_init_4` / `__kmpc_dispatch_next_4`, showing dispatch-style schedule lowering.
- Chunk-sensitive variants are visible where the captured scalar `M` is forwarded into scheduling runtime calls instead of a constant chunk.
- Dispatch-based cases also check metadata propagation with `!llvm.access.group` and `!llvm.loop`.

ABI/data-model notes from `CHECK15` vs `CHECK17`:
- The two check families validate materially different layouts: `CHECK15` is pointer/alignment/i32-heavy, while `CHECK17` widens many offload-facing values to `i64` and uses 8-byte alignment.
- `CHECK17` explicitly checks zext/trunc boundaries between source `i32` loop vars and widened offload/kernel ABI values. This is important for regressions in argument marshalling and outlined function signatures.

Integration role:
- This is not executable feature code; it is a compiler regression test that locks down emitted IR for OpenMP offload lowering.
- It sits at the boundary between Clang codegen and the OpenMP/libomptarget runtime ABI, especially around captured scalars, VLAs, mapping tables, and schedule-specific runtime selection.

Risks and fragility:
- Extremely brittle to benign IR shape changes: symbol numbering, temporary structure, alignment, or runtime-call argument order changes will break the test.
- The `CHECK17` path visibly widens values to `i64` and later narrows some loop bounds back to `i32`; if real trip counts exceeded 32-bit range, this pattern would deserve scrutiny.
- Repetition across many line-specific regions increases maintenance cost and makes it easy to miss inconsistent updates between static and dispatch variants.

Study notes:
- Read this chunk as a matrix: host launch packing, fallback call, top-level offload entrypoint, `teams` outlined function, then inner worker outlined function.
- Compare `l139` vs `l143`, `l147` vs `l155`, and template `l112/l116/l120/l124/l128` to see how schedule style and extra captured chunk expressions change runtime entrypoints and kernel-argument counts.
- The `CHECK15`/`CHECK17` split is the fastest way to understand which assertions are semantic and which are ABI-width specific.

### Chunk 4: `chunk-d694cc06e363-00004-of-00005`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp`

Partial view of a Clang LLVM IR FileCheck test for OpenMP `target teams distribute parallel for schedule` codegen. The chunk is dominated by `CHECK17` and `CHECK19` expectations for generated host/device IR around offload regions at source-line-derived names such as `_main_l139`, `_main_l143`, `_main_l147`, `_main_l151`, `_main_l155`, plus templated `tmain<int, 10>` regions `_l112`, `_l116`, `_l120`, `_l124`, and `_l128`.

Important symbols and configurations:
- `main` and `_Z5tmainIiLi10EEiT_` validate host-side offload setup.
- `__omp_offloading_*` functions validate target entry points and nested outlined functions.
- `__tgt_target_kernel` is checked for launching target kernels with `__tgt_kernel_arguments`.
- `__kmpc_fork_teams` launches teams regions; `__kmpc_fork_call` launches nested parallel regions.
- `__kmpc_for_static_init_4` / `__kmpc_for_static_fini` cover static scheduling paths.
- `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit` cover dynamic/dispatched scheduling paths.
- `CHECK17` uses 64-bit-looking lowering for captured values and pointer-aligned allocas; `CHECK19` shows 32-bit-sized captured values and alignments, so the test is comparing ABI-sensitive lowering variants.

The generated logic repeatedly checks loop preconditions, computes captured upper bounds like `n - 1`, initializes combined team-distribute bounds, bounds-clamps upper limits, and emits nested outlined loops that store `0` into `A[i]`. For schedule variants with a runtime chunk size, an extra captured expression is passed through offload argument arrays and into `__kmpc_for_static_init_4` or `__kmpc_dispatch_init_4`.

Dependencies are entirely LLVM/OpenMP codegen/runtime ABI-facing: FileCheck variable syntax, LLVM IR constructs, OpenMP runtime entry points, offload map arrays such as `.offload_sizes.*` and `.offload_maptypes.*`, and metadata like `!nonnull`, `!align`, `!llvm.access.group`, and `!llvm.loop`.

Integration role: this test locks down exact Clang lowering for target offload kernel argument packing, fallback host calls on `__tgt_target_kernel` failure, teams/parallel outlining boundaries, static vs dispatch scheduling runtime calls, VLA mapping, and template-instantiated target regions.

Risks and study notes:
- The checks are brittle by design: small IR naming, outlining, runtime ABI, alignment, or metadata changes can require large updates.
- Schedule-kind magic constants such as `91`, `92`, `34`, and `1073741859` are central to the expectations.
- The host fallback paths are as important as successful offload paths.
- Pay attention to width differences between `CHECK17` and `CHECK19`; they are testing ABI-sensitive behavior, not just control flow.

### Chunk 5: `chunk-d694cc06e363-00005-of-00005`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_codegen.cpp`

This chunk is a large `FileCheck` expectation block for Clang OpenMP code generation, specifically `CHECK19` output for `target teams distribute parallel for schedule(...)` variants in a templated `tmain<int, 10>`-style function. It validates both host-side offload launch setup and device-side outlined OpenMP runtime calls.

Important visible symbols and patterns:

- Host launch path builds `__tgt_kernel_arguments` objects and calls `__tgt_target_kernel`.
- Mapping arrays are checked explicitly: `.offload_baseptrs`, `.offload_ptrs`, `.offload_mappers`, plus `.offload_sizes.*` and `.offload_maptypes.*`.
- Failed offload paths branch to `omp_offload.failed*` and directly call the generated outlined target function as host fallback.
- Device entry functions include generated names for source line variants `l112`, `l116`, `l120`, `l124`, and `l128`.
- Teams regions call `__kmpc_fork_teams`.
- Nested parallel regions call `__kmpc_fork_call`.
- Static loop lowering uses `__kmpc_for_static_init_4` / `__kmpc_for_static_fini`.
- Dynamic/dispatched lowering uses `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit`.
- The loop body writes `0` into `A[i]`, where `A` is checked as a nonnull aligned pointer to `[10 x i32]`.

The chunk compares several schedule forms. Some variants pass only `A` plus a dynamic pointer slot, producing two mapped entries. Others capture `m` / `.capture_expr.` as an `i32`, producing three mapped entries and additional outlined function parameters. The captured chunk size is propagated into runtime calls, either as the last argument to `__kmpc_for_static_init_4` or to `__kmpc_dispatch_init_4`.

Integration role: this is an ABI-sensitive Clang regression test. It pins the LLVM IR contract between Clang’s OpenMP codegen and both libomptarget (`__tgt_target_kernel`, `__tgt_kernel_arguments`) and the OpenMP device runtime (`__kmpc_*`). It also checks metadata-sensitive dynamic loop code with `!llvm.access.group` and `!llvm.loop`.

Risks and maintenance notes:

- The checks are intentionally brittle: temporary numbering, alignment, exact runtime schedule constants, and outlined function shapes are all part of the expected output.
- Pointer alignment is visibly `align 4`, so this `CHECK19` variant appears tied to a 32-bit pointer/data-layout configuration.
- Runtime schedule constants such as `92`, `34`, `33`, and `1073741859` are important but opaque in the chunk; changing OpenMP schedule encoding will require coordinated test updates.
- Kernel argument struct field ordering is ABI-relevant here. Reordering or changing `__tgt_kernel_arguments` initialization would break this test even if source behavior looked equivalent.
- The chunk is only the final part of the file, so command lines, earlier check prefixes, source pragmas, and metadata definitions are not visible here.
