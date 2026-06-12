# Research: sources/llvm-project/libc/src/math/nvptx/CMakeLists.txt

## Purpose
This CMake file registers NVPTX-specific LLVM libc math entrypoint objects. It maps device-target source files to the public math headers and supplies special compile options for gamma-family functions.

## Important APIs/Data Structures
Important build APIs are repeated `add_entrypoint_object(...)` calls. Entrypoints registered in this file include `ceil`, `ceilf`, `copysign`, `copysignf`, `fabs`, `fabsf`, `floor`, `floorf`, `fma`, `fmaf`, `fmax`, `fmaxf`, `fmin`, `fminf`, `fmod`, `fmodf`, `nearbyint`, `nearbyintf`, `remainder`, `remainderf`, `rint`, `rintf`, `round`, `sqrt`, `sqrtf`, `trunc`, `truncf`, `tgamma`, `tgammaf`, `lgamma`, `lgamma_r`.

## Control Flow
CMake control flow is declarative and linear: each block names one entrypoint, lists its `.cpp` source, associates the parent math header, and optionally adds `${bitcode_link_flags}` for `tgamma`, `tgammaf`, `lgamma`, and `lgamma_r`.

## Dependencies
Build dependencies mentioned: None visible in this file.

## Integration Points
This file is selected when the math source tree is built for the NVPTX target, replacing or supplementing generic math objects with builtin-backed device implementations.

## Risks
Risks include missing headers, entrypoint/source naming drift, and omitted bitcode link flags for functions that need device-library linkage.

## Test/Build Signals
Build signal is CMake configuration plus NVPTX object compilation. Test signal should confirm every registered entrypoint has a source/header pair and device-side execution coverage.

