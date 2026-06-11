# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-device-odr-use.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-device-odr-use.cpp`
Purpose: rejects ODR-use of `sycl_kernel_entry_point` functions from device-emitted code. Important symbols: `skep`, `SKL::mskep/smskep/operator()`, helper `df`, `sedf`, kernel-name template `KN`. Dependencies: separate host/device verification. Integration role: enforces the model that kernel entry points define offload kernels but are not callable/ODR-usable as ordinary device functions; non-ODR uses like `decltype`, `noexcept`, `typeid` are allowed. Risks: depends on emitted-code reachability analysis, so false positives/negatives are possible if call graph handling changes. Study notes: this file explains the practical meaning of the attribute better than the appertainment tests do.
