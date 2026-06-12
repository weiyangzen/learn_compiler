# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-config.h

## Purpose
This header centralizes default Octeon executive configuration constants. It fixes queue counts, FPA pool sizing, FAU register allocation, scratchpad reservations, and helper-layer defaults for packet input, tagging, and backpressure.

## Important APIs/Data Structures
- Platform macros such as `CVMX_LLM_NUM_PORTS`, `CVMX_NULL_POINTER_PROTECT`, `CVMX_ENABLE_DEBUG_PRINTS`, and `CVMX_ENABLE_PARAMETER_CHECKING`.
- PKO sizing macros: `CVMX_PKO_QUEUES_PER_PORT_*` and `CVMX_PKO_MAX_PORTS_*`.
- FPA layout macros: `CVMX_FPA_POOL_*_SIZE`, `CVMX_FPA_PACKET_POOL`, `CVMX_FPA_WQE_POOL`, and `CVMX_FPA_OUTPUT_BUFFER_POOL`.
- FAU register-allocation enums and address macros: `cvmx_fau_reg_64_t`, `cvmx_fau_reg_32_t`, `cvmx_fau_reg_16_t`, `cvmx_fau_reg_8_t`, `CVMX_FAU_REG_AVAIL_BASE`, and `CVMX_FAU_REG_END`.
- Scratchpad and helper-policy macros such as `CVMX_SCR_SCRATCH`, `CVMX_HELPER_FIRST_MBUFF_SKIP`, `CVMX_HELPER_ENABLE_BACK_PRESSURE`, and the `CVMX_HELPER_INPUT_TAG_*` selectors.

## Control Flow
There is no runtime logic here. The control flow effect is indirect: the rest of the Octeon stack compiles in these constants and uses them to choose queue depths, pool mappings, scratch locations, and helper behavior.

## Dependencies
- Several macros depend on symbols defined elsewhere, including `CVMX_CACHE_LINE_SIZE`, `CVMX_HELPER_PKO_MAX_PORTS_INTERFACE*`, `CVMX_POW_TAG_TYPE_ORDERED`, and `CVMX_PIP_PORT_CFG_MODE_SKIPL2`.
- The FAU register enums are part of a global allocation contract shared with `cvmx-fau.h`.

## Integration Points
- FPA setup code consumes the pool IDs and sizes.
- PKO and helper code uses the queue-per-port limits.
- Packet-input configuration picks up the tag-selection and buffer-skip defaults.
- Any subsystem needing an unallocated FAU or scratch region starts at `CVMX_FAU_REG_AVAIL_BASE` or `CVMX_SCR_REG_AVAIL_BASE`.

## Risks
- This file is effectively a policy header, so changing values can have system-wide performance or ABI consequences.
- Several pools default to size zero; code that assumes all pools are provisioned will fail at runtime.
- Because many constants are compile-time only, mismatches across separately built components can be difficult to diagnose.

## Test/Build Signals
- Successful full-tree compilation is the main build signal because many other headers depend on these constants.
- Runtime validation includes FPA provisioning, packet receive path correctness, and expected PKO queue topology.
