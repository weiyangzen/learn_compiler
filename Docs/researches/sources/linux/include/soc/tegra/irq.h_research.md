# Research: sources/linux/include/soc/tegra/irq.h

## Purpose

This header exposes a Tegra ARM interrupt helper for checking whether a software-generated interrupt is pending.

## Important APIs/data structures

- `tegra_pending_sgi()`: returns whether a pending SGI is visible to Tegra-specific ARM interrupt handling code.

## Control flow

On ARM Tegra builds, callers invoke the real implementation. On all other builds, the inline stub returns `false`, so generic code can compile without Tegra interrupt support.

## Dependencies

The header includes Linux types and gates the declaration on both `CONFIG_ARM` and `CONFIG_ARCH_TEGRA`.

## Integration points

The API integrates low-level Tegra power-management or interrupt paths that need to decide whether a CPU has a pending SGI before entering or remaining in an idle/suspend state.

## Risks

The non-Tegra stub always reports no pending SGI, so this API must not be used as a generic interrupt predicate outside the guarded Tegra ARM context. Incorrect use around CPU idle can lead to missed wake or unnecessary idle aborts.

## Test/build signals

Build coverage should include ARM Tegra and non-ARM/non-Tegra configurations. Runtime signals include correct idle/suspend behavior when SGIs are sent to CPUs and no unresolved symbols when Tegra IRQ support is absent.
