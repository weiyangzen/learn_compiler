# Research: sources/llvm-project/libc/src/mathvec/generic/CMakeLists.txt

## Purpose
This CMake file registers the generic SIMD `expf` mathvec entrypoint. Its role is to make the vector exponential implementation buildable as an LLVM libc entrypoint rather than a loose support routine, pairing the generic source file with the public mathvec declaration and the support implementation that performs lane-wise computation.

## Important APIs/Data Structures
Important build API is `add_entrypoint_object(expf ...)`. The block names the logical entrypoint `expf`, assigns `expf.cpp` as its source, assigns `../expf.h` as its implementation header, and records dependencies on `libc.src.__support.macros.properties.cpu_features` and `libc.src.__support.mathvec.expf`. The relevant data shape is build metadata rather than runtime C++ data: source list, header list, dependency labels, and the `FLAGS` list containing `ROUND_OPT` and `FMA_OPT`.

## Control Flow
The file has no runtime control flow. Configuration-time flow is a single declarative block: CMake evaluates `add_entrypoint_object`, creates the entrypoint target, attaches the source/header pair, resolves the support dependencies, and applies the rounding/FMA optimization flags to the generated target. Those flags are important because the paired C++ file forwards to vector math support whose code generation can depend on fused multiply-add and rounding-related options.

## Dependencies
Build dependencies mentioned: `libc.src.__support.macros.properties.cpu_features`, `libc.src.__support.mathvec.expf`. The CPU feature dependency supports the symbol-selection macros used by `generic/expf.cpp`, while the mathvec support dependency supplies the actual SIMD exponential algorithm. The header dependency `../expf.h` ties this build target to the `cpp::simd<float>` declaration.

## Integration Points
It connects the mathvec generic implementation to LLVM libc's entrypoint build graph. The registered target is the build-side counterpart of `src/mathvec/expf.h` and `src/mathvec/generic/expf.cpp`; higher-level libc build configuration can include this entrypoint when vector math is enabled for a target. It also establishes the expected relationship between vector ABI symbol selection in C++ and the support libraries exposed through CMake labels.

## Risks
Risks include missing CPU feature/mathvec support dependencies or inconsistent optimization flags across vector builds. A stale source/header pairing would break the entrypoint at compile time, while a missing feature dependency could leave `LIBC_TARGET_CPU_HAS_*` selection unavailable or inconsistent. Incorrect flags can change numerical code generation, so tests need to distinguish intended vector optimizations from accidental ABI or accuracy changes.

## Test/Build Signals
Build signal is CMake generation and compilation of the mathvec `expf` object for vector-capable targets. Useful verification includes checking that the target links with `libc.src.__support.mathvec.expf`, that CPU-feature symbol prefixes are available to `generic/expf.cpp`, and that vector `expf` tests compare SIMD lanes against scalar/reference results under the same rounding and FMA assumptions.
