# Research: sources/linux/drivers/cpuidle/cpuidle-psci.h

## Purpose
This header exposes the small shared interface between the main PSCI cpuidle driver and the PSCI PM-domain helper.

## Important APIs/Data Structures
- Forward declarations for `struct device_node` and `struct generic_pm_domain`.
- `psci_set_domain_state()` lets the PM-domain layer communicate the chosen domain idle state back to the runtime PSCI cpuidle path.
- `psci_dt_parse_state_node()` exposes the DT parser for `arm,psci-suspend-param`.

## Control Flow
- `cpuidle-psci-domain.c` calls `psci_set_domain_state()` when OSI-managed domain power-off chooses a shared state.
- Both PSCI source files can reuse `psci_dt_parse_state_node()` to interpret DT state nodes consistently.

## Dependencies
- Implemented by `cpuidle-psci.c`.
- Consumed by `cpuidle-psci-domain.c`.

## Integration Points
- Acts as the internal header that keeps PSCI cpuidle runtime code and genpd topology code aligned without exposing extra framework details.

## Risks
- It is a tiny internal ABI; mismatched declarations versus implementation would break PSCI cpuidle integration immediately.

## Test/Build Signals
- Build signal is successful inclusion by both PSCI source files.
- Consistency check is that the declarations remain synchronized with `cpuidle-psci.c`.
