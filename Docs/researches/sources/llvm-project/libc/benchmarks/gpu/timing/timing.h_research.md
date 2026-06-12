# Research: sources/llvm-project/libc/benchmarks/gpu/timing/timing.h

## Purpose
This header selects the architecture-specific GPU timing implementation for benchmark code.

## Important APIs/Data Structures
It conditionally includes `amdgpu/timing.h` when `LIBC_TARGET_ARCH_IS_AMDGPU` is set or `nvptx/timing.h` when `LIBC_TARGET_ARCH_IS_NVPTX` is set.

## Control Flow
Benchmark framework headers include this selector, and preprocessing chooses the correct implementation based on libc architecture macros.

## Dependencies
It depends on `src/__support/macros/properties/architectures.h` and the architecture-specific timing headers.

## Integration Points
This is the stable include path used by `LibcGpuBenchmark.h`, insulating benchmark sources from architecture-specific header paths.

## Risks
Unsupported architectures hit a preprocessor error. Architecture macros must be set consistently by the libc build configuration.

## Test/Build Signals
Successful GPU benchmark compilation for AMDGPU or NVPTX validates selection; other targets should fail clearly with `unsupported platform`.
