# Research: sources/linux/arch/mips/include/asm/ip32/mace.h

## Purpose
Definitions for the SGI MACE (Multimedia, Audio and Communications Engine). It acts as a board or SoC contract that platform code uses to describe address maps, interrupt bits, and feature wiring.

## Important APIs/Data Structures
Key structs include `struct mace_pci`, `struct mace_video`, `struct mace_ethernet`, `struct mace_audio`, `struct mace_parport`, `struct mace_isactrl`. Typedef aliases include `ust_msc`. The macro surface is anchored by `MACE_BASE`, `MACEPCI_ERROR_MASTER_ABORT`, `MACEPCI_ERROR_TARGET_ABORT`, `MACEPCI_ERROR_DATA_PARITY_ERR`, `MACEPCI_ERROR_RETRY_ERR`, `MACEPCI_ERROR_ILLEGAL_CMD`, `MACEPCI_ERROR_SYSTEM_ERR`, `MACEPCI_ERROR_INTERRUPT_TEST`, `MACEPCI_ERROR_PARITY_ERR`, `MACEPCI_ERROR_OVERRUN`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `MACE_BASE`, `MACEPCI_ERROR_MASTER_ABORT`, `MACEPCI_ERROR_TARGET_ABORT`, `MACEPCI_ERROR_DATA_PARITY_ERR`, `MACEPCI_ERROR_RETRY_ERR`, `MACEPCI_ERROR_ILLEGAL_CMD`, `MACEPCI_ERROR_SYSTEM_ERR`, `MACEPCI_ERROR_INTERRUPT_TEST`.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types. Compile-time variation is controlled by `CONFIG_ADDR`.

## Integration Points
SGI IP32 platform code uses these constants to program CRIME/MACE blocks and route interrupts.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 365 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds. Runtime confidence usually depends on platform-specific boot and device initialization succeeding, since many values are hardware-facing.
