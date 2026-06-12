# Research: sources/linux/arch/x86/include/asm/amd/nb.h

## Purpose
This header defines the public x86 interfaces for AMD northbridge discovery, feature queries, GART handling, NUMA init, and L3 cache partition/subcache metadata.

## Important APIs/Data Structures
- `struct amd_nb_bus_dev_range`, `struct amd_l3_cache`, `struct amd_northbridge`, and `struct amd_northbridge_info` describe the northbridge topology and L3 cache controls.
- Feature bits `AMD_NB_GART`, `AMD_NB_L3_INDEX_DISABLE`, and `AMD_NB_L3_PARTITIONING` label optional capabilities.
- APIs include `amd_nb_num()`, `amd_nb_has_feature()`, `node_to_amd_nb()`, `amd_get_mmconfig_range()`, `amd_flush_garts()`, and L3 subcache setters/getters.

## Control Flow
- With `CONFIG_AMD_NB`, callers get real declarations.
- Without it, the header provides constant/NULL/false stubs so dependent code still builds.
- `amd_gart_present()` contains inline policy to identify CPU families where the legacy GART is expected.

## Dependencies
- Depends on PCI and IO resource types plus AMD node helpers from `amd/node.h`.

## Integration Points
- Used by memory-management, NUMA, cache-partitioning, and perf-adjacent code that needs AMD northbridge topology or feature state.

## Risks
- CPU-family checks for GART are embedded policy and can become stale as families evolve.
- Stubbed builds can hide missing runtime functionality until AMD-specific features are exercised.

## Test/Build Signals
- Build coverage across `CONFIG_AMD_NB` states is important.
- Runtime signals include correct NUMA/MMCONFIG/GART behavior and accurate L3 feature reporting on AMD systems.
