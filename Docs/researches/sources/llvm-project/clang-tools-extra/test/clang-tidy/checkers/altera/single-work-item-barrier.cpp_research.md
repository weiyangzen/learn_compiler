# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/altera/single-work-item-barrier.cpp

## Purpose
Covers `altera-single-work-item-barrier`, warning about barriers in kernels that look like single-work-item kernels because they do not call ID functions.

## Important APIs/Data Structures
Uses OpenCL kernel declarations, `barrier`, `work_group_barrier`, `get_global_id`, `get_local_id`, `CLK_GLOBAL_MEM_FENCE`, and `reqd_work_group_size` attributes. Representative declarations: `void __kernel error_barrier_no_id(__global int * foo, int size) {`; `void __kernel success_barrier_global_id(__global int * foo, int size) {`; `int tid = get_global_id(0);`; `void __kernel success_barrier_local_id(__global int * foo, int size) {`; `int tid = get_local_id(0);`.

## Control Flow
Four preprocessor-controlled scenarios vary OpenCL version and Altera Offline Compiler version. Each scenario has an error kernel with a barrier and no ID call, success kernels with global/local ID calls, non-kernel functions, and newer-AOC work-group-size exceptions. The source has 300 lines, 12 CHECK directives, and 6 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Runs four `%check_clang_tidy` invocations with different `-cl-std`, defines, and `AOCVersion` config values. RUN lines: `RUN: %check_clang_tidy -check-suffix=OLDCLOLDAOC %s altera-single-work-item-barrier %t -- -header-filter=.* "--" -cl-std=CL1.2 -c -DOLDCLOLDAOC` | `RUN: %check_clang_tidy -check-suffix=NEWCLOLDAOC %s altera-single-work-item-barrier %t -- -header-filter=.* "--" -cl-std=CL2.0 -c -DNEWCLOLDAOC` | `RUN: %check_clang_tidy -check-suffix=OLDCLNEWAOC %s altera-single-work-item-barrier %t -- -config='{CheckOptions: { altera-single-work-item-barrier.AOCVersion: 1701}}' -header-filter=.* "--" -cl-std=CL1.2 -c -DOLDCLNEWAOC` | `RUN: %check_clang_tidy -check-suffix=NEWCLNEWAOC %s altera-single-work-item-barrier %t -- -config='{CheckOptions: { altera-single-work-item-barrier.AOCVersion: 1701}}' -header-filter=.* "--" -cl-std=CL2.0 -c -DNEWCLNEWAOC`

## Integration Points
Connects checker behavior to OpenCL language version and vendor compiler version policy, including different warning text for old versus new AOC behavior. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Diagnostics depend on configuration, preprocessor branches, and correct recognition of kernel functions. Misidentifying ID calls or attributes changes whether barriers are considered problematic.

## Test/Build Signals
Build/test signal is the lit RUN command count (4) for clang-tidy. Diagnostic behavior is asserted by 12 total CHECK lines.
