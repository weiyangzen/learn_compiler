# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_profile.h

## Purpose
This header declares the resource profile request used to size MTHCA HCA context memory and the function that translates it into initialization parameters.

## Important APIs and Data Structures
`struct mthca_profile` contains requested counts for QPs, responder database entries per QP, SRQs, CQs, multicast groups, MPTs, MTTs, UD address vectors, UARs, UARC size, and FMR-reserved MTTs. `mthca_make_profile()` is the exported builder.

## Control Flow
Callers populate `struct mthca_profile` from module/device policy, then pass it with firmware limits and an `init_hca` structure to `mthca_make_profile()`. The implementation computes actual layout and mutates both `dev->limits` and `init_hca`.

## Dependencies
The header includes `mthca_dev.h` and `mthca_cmd.h`, because profile construction needs device state, firmware limits, and HCA init parameter definitions.

## Integration Points
Main device initialization uses this contract before table setup. Resource-specific files such as QP, SRQ, MR, MCG, and UAR consume the resulting counts and base addresses indirectly through `dev->limits` and device sub-tables.

## Risks
This structure is a dense policy surface: changing fields, units, or interpretation affects firmware layout globally. `fmr_reserved_mtts` interacts with MR table initialization, while `uarc_size` affects doorbell page mapping and userspace ABI responses.

## Test and Build Signals
Any header change should rebuild the MTHCA init path. Runtime signals are successful profile generation, `INIT_HCA` acceptance, and consistent resource limits returned by `query_device`.
