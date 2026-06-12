# Research: sources/llvm-project/compiler-rt/lib/profile/InstrProfilingBuffer.c

## Purpose
This file computes raw-profile buffer sizes and writes profile data into caller-provided memory. It also owns continuous-mode state and section-size helper APIs.

## Important APIs/Data Structures
Important APIs include `__llvm_profile_is_continuous_mode_enabled`, `__llvm_profile_enable_continuous_mode`, `__llvm_profile_disable_continuous_mode`, `__llvm_profile_set_page_size`, `__llvm_profile_get_size_for_buffer`, section size/count helpers, `__llvm_profile_get_padding_sizes_for_counters`, `__llvm_profile_get_size_for_buffer_internal`, `initBufferWriter`, `__llvm_profile_write_buffer`, and `__llvm_profile_write_buffer_internal`.

## Control Flow
Continuous mode is enabled only when both the flag and page size are set. Size calculation collects live section ranges, computes data/counter/bitmap/name/vtable sizes, calculates padding, includes binary ID size, and returns the full raw profile size. Buffer writing initializes a `ProfDataWriter` backed by `lprofBufferWriter` and delegates to `lprofWriteData` or `lprofWriteDataImpl`.

## Dependencies
The file depends on `InstrProfiling.h`, `InstrProfilingInternal.h`, and `InstrProfilingPort.h`. It calls section-boundary functions, `__llvm_write_binary_ids`, and writer routines declared internally.

## Integration Points
This file is used both by user-facing buffer APIs and by file/continuous-mode code that needs exact profile layout sizes. It intentionally keeps continuous-mode state outside `InstrProfilingFile.c` to preserve libc-free layering for some builds.

## Risks
Padding logic is platform-sensitive: Apple continuous mode page-aligns counters and bitmap, while other paths use 8-byte padding. Some size calculations pass zero vtable sizes into padding calculations, which must stay consistent with writer behavior.

## Test/Build Signals
Useful signals include `__llvm_profile_get_size_for_buffer` matching the bytes written by `__llvm_profile_write_buffer`, and continuous mode reporting enabled only after page size setup.
