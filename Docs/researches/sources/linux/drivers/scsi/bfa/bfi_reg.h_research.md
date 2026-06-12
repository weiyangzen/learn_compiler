# Research: sources/linux/drivers/scsi/bfa/bfi_reg.h

## Purpose
`bfi_reg.h` is a register-map header for QLogic/Brocade BR-series Fibre Channel adapter ASICs. It gives the rest of the BFA driver symbolic offsets and bit masks for host function interrupts, mailbox/command-status windows, PLL and reset control, semaphores, ASIC personalities, Catapult-2 specific register blocks, and shared SRAM address translation.

## Important APIs/Data Structures
This file has no functions or C structs. Its API is a set of preprocessor constants and small field-construction macros.

- Host function registers: `HOSTFN*_INT_STATUS`, `HOSTFN*_INT_MSK`, `HOST_PAGE_NUM_FN*`, `HOST_MSIX_ERR_INDEX_FN*`.
- PLL/reset fields: `APP_PLL_LCLK_CTL_REG`, `APP_PLL_SCLK_CTL_REG`, `__APP_PLL_*`, `PSS_CTL_REG`, `__PSS_LPU*_RESET`, `__PSS_LMEM_*`.
- Host/LPU mailbox and command-status registers: `HOSTFN*_LPU*_CMD_STAT`, `LPU*_HOSTFN*_CMD_STAT`, `HOSTFN*_LPU_MBOX*`, `LPU_HOSTFN*_MBOX*`.
- Personality and operation mode fields: `FNC_PERS_REG`, `OP_MODE`, `__GLOBAL_FCOE_MODE`, function active/mode/port-map/interrupt status masks.
- Catapult-2 register blocks: `CT2_PCI_CPQ_BASE`, `CT2_PCI_APP_BASE`, `CT2_HOSTFN_*`, `CT2_HOST_SEM*`, `CT2_APP_PLL_*`, `CT2_NFC_*`, `CT2_CSI_*`.
- Semantic aliases: `BFA_IOC*_HBEAT_REG`, `BFA_IOC*_STATE_REG`, `BFA_FW_USE_COUNT`, with CT2 variants.
- Interrupt bit masks: `__HFN_INT_*`, `__HFN_INT_*_CT2`, plus function masks for queue and mailbox ownership.

## Control Flow
There is no runtime control flow. The intended flow is compile-time selection of register offsets and masks by other BFA source files, followed by MMIO reads/writes against those symbolic addresses. Field macros such as `__APP_PLL_SCLK_FBCNT(_v)` shift caller-provided values into hardware-defined bit positions.

## Dependencies
The header is self-contained. It relies only on the C preprocessor and is included by other BFA driver files that perform MMIO, firmware bootstrap, IOC heartbeat/state management, interrupt masking, and ASIC-specific initialization.

## Integration Points
Integration is with the BFA hardware-control path:

- Interrupt handlers and enable/disable paths use the `HOSTFN*` and `__HFN_INT_*` constants.
- Firmware/IOC initialization uses mailbox, command-status, semaphore, heartbeat, state, and firmware-use-count aliases.
- ASIC reset and PLL setup code uses `PSS_*`, `APP_PLL_*`, `CT2_*`, and NFC/CSI/MAC reset bits.
- Shared-memory access code can translate firmware memory addresses with `PSS_SMEM_PGNUM()` and `PSS_SMEM_PGOFF()`.

## Risks
Register definitions are a hard ABI with the adapter ASIC. Wrong offsets or bit shifts can cause device initialization failures, missed interrupts, firmware mailbox corruption, or unsafe reset sequencing. Some names are reused across legacy and CT2 blocks, so call sites must choose the correct generation-specific constant. Field macros do not mask input values before shifting, so callers must provide bounded values.

## Test/Build Signals
Build signal is primarily whether BFA sources including this header compile. Runtime validation requires adapter initialization, firmware heartbeat, mailbox traffic, and interrupt delivery on supported BR-series hardware. There are no local unit-test hooks in this header.
