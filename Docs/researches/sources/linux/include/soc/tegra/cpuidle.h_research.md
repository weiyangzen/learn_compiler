# Research: sources/linux/include/soc/tegra/cpuidle.h

## Purpose

This header exposes a single coordination hook from Tegra PCIe or interrupt users into the Tegra CPU idle implementation.

## Important APIs/data structures

- `tegra_cpuidle_pcie_irqs_in_use()`: notifies the Tegra cpuidle code that PCIe interrupts are in use, allowing idle-state policy to account for wake or interrupt constraints.

## Control flow

When `CONFIG_ARM_TEGRA_CPUIDLE` is enabled, callers invoke the real function implemented by Tegra cpuidle code. Otherwise the inline stub does nothing, allowing PCIe-related code to compile without requiring Tegra cpuidle support.

## Dependencies

The header has no external includes. Its behavior is entirely controlled by `CONFIG_ARM_TEGRA_CPUIDLE`.

## Integration points

The function is a lightweight integration point between Tegra cpuidle and device subsystems whose interrupts affect deep idle safety, especially PCIe. It lets such code declare usage without directly depending on cpuidle internals.

## Risks

Because the disabled stub is a no-op, missing cpuidle configuration will not be visible at build time. The API also has no argument or return value, so it communicates only a global condition and cannot distinguish devices, IRQs, or lifetimes.

## Test/build signals

Build coverage should include ARM Tegra cpuidle enabled and disabled. Runtime signals are indirect: PCIe interrupt use should not break wake behavior or deep idle transitions on systems with the real cpuidle implementation, and non-cpuidle builds should continue probing callers without unresolved symbols.
