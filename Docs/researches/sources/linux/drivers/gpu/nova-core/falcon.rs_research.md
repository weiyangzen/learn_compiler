# Research: sources/linux/drivers/gpu/nova-core/falcon.rs

## Purpose
This file provides generic support for NVIDIA Falcon microcontrollers. It abstracts Falcon engines, firmware load targets, secure boot ROM parameters, PIO/DMA loading, reset/start/mailbox operations, and chipset-specific behavior delegated through a HAL.

## Important APIs and Data Structures
Key enums include `FalconCoreRev`, `FalconSecurityModel`, `FalconModSelAlgo`, `DmaTrfCmdSize`, `PeregrineCoreSelect`, `FalconMem`, `FalconFbifTarget`, and `FalconFbifMemType`. `FalconEngine` identifies an engine's PFALCON/PFALCON2 register bases. `FalconDmaLoadTarget`, `FalconBromParams`, `FalconDmaLoadable`, `FalconPioLoadable`, and `FalconFirmware` define firmware loading contracts. `Falcon<E>` owns a chipset-specific `FalconHal<E>` and device reference.

## Control Flow
`Falcon::new()` chooses a HAL for the chipset. `reset()` resets the engine, selects Falcon core where needed, waits for memory scrubbing, and writes the RM register. PIO loading writes IMEM/DMEM words through Falcon ports, programs BROM registers, and sets the boot vector. DMA loading stages firmware into coherent memory, configures FBIF, transfers 256-byte blocks to IMEM/DMEM, programs BROM, and sets the boot vector. `boot()` writes optional mailboxes, starts the CPU, waits for halt, and returns mailbox results.

## Dependencies
It depends on kernel DMA/coherent allocations, MMIO register APIs, polling, timeouts, device references, generated `regs`, numeric conversion helpers, and the `falcon::hal` implementations. Firmware-specific modules implement the loadable/firmware traits.

## Integration Points
`Gpu::new()` creates GSP and SEC2 Falcon instances. GSP boot uses Falcon reset/load/boot for FWSEC, SEC2 Booter, and GSP startup. Firmware modules provide `FalconDmaLoadable`/`FalconFirmware` implementations consumed by this layer.

## Risks
Firmware offsets, lengths, and DMA alignment are security- and stability-sensitive. DMA transfers must be 256-byte aligned and fit the coherent object; violations return errors. PIO writes require 4-byte-aligned images. Mailbox status conventions are firmware-specific and must be checked by callers. HAL selection must match register behavior for each chipset.

## Test/Build Signals
Build coverage validates trait implementations and register wrappers. Runtime signals include successful Falcon reset without memory-scrub timeouts, firmware load success, mailbox zero status for FWSEC/Booter paths, and RISC-V active detection during GSP boot.
