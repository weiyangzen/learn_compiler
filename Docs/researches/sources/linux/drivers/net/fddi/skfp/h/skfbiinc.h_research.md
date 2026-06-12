# Research: sources/linux/drivers/net/fddi/skfp/h/skfbiinc.h

## Purpose
This header provides derived FBI/SKFP definitions for C and assembly users. It collects common interrupt masks, FORMAC register aliases, transfer-mode aliases, and default driver callback macros.

## Important APIs/Data Structures
Key macros include `ERR_FLAGS`, `IMASK_FAST`, `ISR_MASK`, `FMA_*` FORMAC address aliases, status-register aliases, `TMODE_RRQ`, `TMODE_WAQ2`, `TMODE_WAQ0`, `TMODE_WSQ`, and `HSRA`. It also supplies default no-op definitions for `DRV_PCM_STATE_CHANGE()` and `DRV_RMT_INDICATION()` when the OS driver does not override them.

## Control Flow
There is no runtime flow in the header. The interrupt masks determine which hardware sources can reach the ISR, while callback macros control whether state-change notifications become no-ops or OS-specific hooks.

## Dependencies
It includes `supern_2.h` and depends on FORMAC, PLC, interrupt-source, and register-address macros defined there and in `skfbi.h`. PCI and SUPERNET feature macros choose which masks and aliases are emitted.

## Integration Points
`drvfbi.c` uses `ISR_MASK` during board start and calls the defaultable PCM/RMT hooks. Low-level ISR code can use the assembly-friendly aliases. `fplustm.c` and other hardware modules share the same FORMAC address aliasing conventions.

## Risks
Interrupt mask composition affects system liveness; missing bits can hide required events, while extra bits can cause unexpected ISR load. Default no-op callbacks make OS notification optional, which can hide missing integration in a port. Aliases must track underlying register definitions for SUPERNET_3 and PCI variants.

## Test/Build Signals
Build with PCI/SUPERNET_3 to validate all aliases. Runtime validation should confirm expected interrupt sources are enabled, PCM/RMT callback overrides fire when supplied, and default no-op callbacks do not break generic SMT logic.
