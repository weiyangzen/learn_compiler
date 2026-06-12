# Research: sources/linux/arch/x86/include/asm/amd/ibs.h

## Purpose
This header defines AMD Instruction-Based Sampling register layouts, data-source encodings, and the perf-side capture buffer format.

## Important APIs/Data Structures
- Unions `ibs_fetch_ctl`, `ibs_op_ctl`, `ibs_op_data`, `ibs_op_data2`, `ibs_op_data3`, and `ic_ibs_extd_ctl` map IBS MSR bitfields.
- Data-source constants describe local cache, DRAM, remote cache, PMEM, IO, and peer-memory sources.
- `struct perf_ibs_data` is the compact perf-facing storage format carrying capability data or IBS register snapshots.

## Control Flow
- Consumers read/write IBS MSRs and interpret them through these unions rather than manual shifts/masks.
- Perf IBS code also uses the data-source constants to convert raw IBS metadata into generic perf sampling information.

## Dependencies
- Depends on AMD MSR index definitions from `<asm/msr-index.h>`.

## Integration Points
- Shared by AMD perf/IBS implementation code and any x86 logic that decodes IBS samples.

## Risks
- Bitfield definitions must stay aligned with AMD PPR documentation; drift would corrupt sample decoding.
- The struct and union layouts are effectively ABI contracts within the IBS subsystem.

## Test/Build Signals
- Runtime signals are correct IBS sample decoding, especially data-source and latency fields.
- Build success confirms the MSR count and structure definitions remain internally consistent.
