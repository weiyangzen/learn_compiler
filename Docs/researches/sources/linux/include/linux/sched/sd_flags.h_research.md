# Research: sources/linux/include/linux/sched/sd_flags.h

## Purpose
Lists scheduler-domain balancing flags through an includer-provided `SD_FLAG()` macro and documents their hierarchical metadata.

## Important APIs/Data Structures
Defines metadata flags `SDF_SHARED_CHILD`, `SDF_SHARED_PARENT`, and `SDF_NEEDS_GROUPS`, then emits `SD_FLAG()` entries such as `SD_BALANCE_NEWIDLE`, `SD_BALANCE_EXEC`, `SD_BALANCE_FORK`, `SD_BALANCE_WAKE`, `SD_WAKE_AFFINE`, `SD_ASYM_CPUCAPACITY`, `SD_SHARE_CPUCAPACITY`, `SD_SHARE_LLC`, `SD_SERIALIZE`, `SD_ASYM_PACKING`, `SD_PREFER_SIBLING`, and `SD_NUMA`.

## Control Flow
This header intentionally errors if included without `SD_FLAG` defined. Includers redefine `SD_FLAG()` to generate enum indexes, bit masks, or debug metadata from the single flag list.

## Dependencies
Depends on preprocessor inclusion context supplied by scheduler topology code.

## Integration Points
Consumed by `linux/sched/topology.h` to generate scheduler-domain flag indexes and bit values, and by debug tables that map flags to names/metadata.

## Risks
Direct inclusion without defining `SD_FLAG` is invalid. Changing metadata can alter which topology levels inherit balancing behavior, affecting load balancing and scalability.

## Test/Build Signals
Build signal is successful generated enum/debug table compilation. Runtime signals include sched-domain topology dumps and load-balancing behavior across SMT, MC, NUMA, and asymmetric-capacity systems.
