# Research: sources/linux/arch/riscv/boot/dts/canaan/Makefile

## Purpose
This Makefile enumerates Canaan Kendryte board DTBs for RISC-V boot builds.

## Important APIs/data structures
It conditionally lists six DTBs under `CONFIG_ARCH_CANAAN`, including `canaan_kd233`, `k210_generic`, and several Sipeed boards.

## Control flow
The board DTBs are injected into the build only when the Canaan platform symbol is selected.

## Dependencies
It depends on `CONFIG_ARCH_CANAAN` and the corresponding DTS sources.

## Integration points
It connects the Canaan/K210 platform choices from `Kconfig.socs` to boot-time DTB outputs.

## Risks
Multiple board entries make stale or duplicate names more likely. Otherwise this is a simple declarative board list.

## Test/build signals
Successful generation of all listed Canaan DTBs when the platform is enabled is the practical validation.
