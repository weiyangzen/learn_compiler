# Research: sources/linux/arch/x86/ras/Kconfig

## Purpose
This Kconfig file defines x86 RAS options for the Correctable Errors Collector, a small PFN-indexed cache that tracks repeated corrected memory errors and can trigger soft-offline behavior.

## Important APIs/Data Structures
- `config RAS_CEC` enables the collector feature when `X86_MCE`, `MEMORY_FAILURE`, and `DEBUG_FS` are present.
- `config RAS_CEC_DEBUG` enables extra debugfs files for testing and inspection and depends on `RAS_CEC`.

## Control Flow
- Kconfig dependency evaluation decides whether the feature can be enabled.
- Help text documents the intended behavior and the limited value on systems without ECC-backed DRAM error reporting.

## Dependencies
- Explicitly depends on machine-check support, memory failure handling, and debugfs.

## Integration Points
- Exposes build-time feature switches for the x86 RAS subsystem.

## Risks
- The help text explicitly warns that the feature is ineffective without ECC memory and BIOS ECC enablement.
- Debug mode exposes testing controls that can simulate error accounting.

## Test/Build Signals
- Selecting `RAS_CEC_DEBUG` implies runtime debugfs files such as `pfn` and `array` under the RAS debug hierarchy.
