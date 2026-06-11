# Research: sources/llvm-project/clang/test/OpenMP/target_codegen.cpp

Source group: `group-005918-cf287789f15b`
Grouped report: `Docs/researches/groups/group-005918-cf287789f15b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_codegen.cpp`
- Purpose: broad host/device codegen regression suite for OpenMP `target` lowering, covering host launch code, device-side outlined kernels, fallback execution, and ABI details.
- Important symbols/configuration: extensive RUN matrix over OpenMP 4.5, 5.0, 5.1, 32/64-bit hosts, PCH reuse, `-fopenmp-simd` negative cases, and target-device recompilation via `-fopenmp-host-ir-file-path`; core symbols include `foo(int)`, `ftemplate`, `fstatic`, `S1::r1`, `S2::zee`, `thread_limit_target`, `TT`, `S1`, `S2`, and many `HVT*`/`OMP_TASK_ENTRY` FileCheck anchors.
- Coverage focus: calls to `__tgt_target_kernel`, `__kmpc_omp_target_task_alloc`, fallback outlined host functions, map base/pointer/size arrays, pointer-width-dependent struct layouts, VLA capture sizing, `device(...)`, `nowait`, `if(...)`, nested `teams`, `thread_limit`, `this` capture, `_Pragma("omp target")`, and critical-region interaction.
- Dependencies: Clang OpenMP codegen, LLVM IR conventions, libomp/libomptarget runtime entrypoint names, FileCheck, and host/device compilation handshake through emitted host bitcode.
- Integration role: this is a high-value ABI regression file for target offloading lowering; it checks both semantic lowering decisions and exact IR/runtime call packaging.
- Risks: extremely brittle. Numeric map-type constants, struct layouts, helper signatures, and pointer-size-specific offsets make it sensitive to any runtime ABI or IR refactor, even if behavior is unchanged.
- Study notes: read the source together with the check blocks; the real “specification” here is the expected IR shape, especially the captured-argument packing and host-fallback outlined function signatures.
