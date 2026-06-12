# Research: sources/linux/tools/arch/x86/include/asm/amd/ibs.h

## Purpose
This x86 header defines AMD Instruction Based Sampling register layouts and data-source constants for perf tooling and driver-related data exchange.

## Important APIs/Data Structures
- Data source constants include `IBS_DATA_SRC_*` and extended `IBS_DATA_SRC_EXT_*` values.
- Union bitfield layouts model IBS MSRs: `ibs_fetch_ctl`, `ibs_op_ctl`, `ibs_op_data`, `ibs_op_data2`, `ibs_op_data3`, and `ic_ibs_extd_ctl`.
- `struct perf_ibs_data` contains a size field, a union for data buffer start or caps, and an array of IBS MSR values sized by `MSR_AMD64_IBS_REG_COUNT_MAX`.

## Control Flow
There is no runtime flow. Consumers overlay raw MSR values with unions to inspect bitfields or populate `perf_ibs_data` buffers.

## Dependencies
It includes `../msr-index.h` for `MSR_AMD64_IBS_REG_COUNT_MAX` and expects fixed-width Linux types such as `__u64`, `u32`, and `u64` from the include context.

## Integration Points
Perf AMD IBS decoding, kernel/user tooling around IBS samples, and MSR dump logic use these definitions to interpret fetch and op sample data.

## Risks
Bitfield layout must match compiler and endian assumptions used by x86 little-endian builds. Hardware revisions may add fields; reserved bits should not be treated as stable data. The flexible `data[0]` style member is legacy and must be handled carefully for allocation sizing.

## Test/Build Signals
Signals include successful x86 perf builds and IBS sample decoding tests that match known MSR bit patterns for fetch, op, data source, and latency fields.
