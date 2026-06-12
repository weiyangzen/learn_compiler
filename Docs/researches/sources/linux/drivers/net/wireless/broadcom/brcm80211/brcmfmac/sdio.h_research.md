# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/sdio.h

## Purpose
`sdio.h` defines SDIO register constants, device state, shared bus-device structures, register/buffer access APIs, and SDIO bus lifecycle entry points for brcmfmac.

## Important APIs/Data Structures
- Constants cover CCCR vendor registers, function enable/ready bits, interrupt bits, function 1 miscellaneous registers, SB backplane address windows, request flags, alignment, watchdog period, and SDIO core register offsets.
- `enum brcmf_sdiod_state` describes bus access state: down, data-ready, or no medium.
- `struct brcmf_sdio_dev` is the lower SDIOD-facing device object: SDIO functions, backplane window, chipcommon core, `struct brcmf_sdio *bus`, Linux device, `struct brcmf_bus *bus_if`, settings, IRQ flags, SG capabilities, firmware names, WoWLAN/power flags, state/freezer, and CLM firmware.
- `struct sdpcmd_regs` maps SDIO core register layout used by the bus code.
- Access macros wrap function 0 and function 1 byte access; declared functions cover 32-bit register I/O, packet/buffer transfers, RAM read/write, abort, SG setup, state/freezer transitions, SDIOD probe/remove, SDIO bus probe/remove/ISR/watchdog/sleep/DPC.

## Control Flow
The header itself is declarative. The intended flow is: SDIOD layer probes an SDIO function pair and builds `struct brcmf_sdio_dev`; `brcmf_sdio_probe()` creates the higher SDIO bus state; interrupt registration routes SDIO IRQs to `brcmf_sdio_isr()`; data movement uses `brcmf_sdiod_send_*`/`recv_*` and RAM/register helpers; removal calls `brcmf_sdio_remove()` and SDIOD cleanup.

## Dependencies
The file includes Linux skbuff and firmware types plus brcmfmac `firmware.h`. It depends on MMC/SDIO types such as `struct sdio_func` being visible to including translation units.

## Integration Points
- Shared by `sdio.c` and the lower SDIOD implementation.
- Exposes `brcmf_sdio_dev` as the bridge between Linux SDIO functions, the common `brcmf_bus`, and the private `struct brcmf_sdio`.
- Provides the low-level I/O API used by SDIO bus logic to access backplane registers, firmware RAM, and frame FIFOs.

## Risks
- Register offsets and bit definitions are hardware contracts; incorrect values can break clocking, interrupts, reset, or data transfer.
- `struct brcmf_sdio_dev` spans lower and upper SDIO layers, so ownership of fields like `bus`, `bus_if`, IRQ flags, and firmware blobs must remain clear.
- Many APIs require the SDIO host to be claimed by the caller; misuse can race with other SDIO operations.

## Test/Build Signals
Compilation validates register layout, accessors, and shared type declarations across SDIO source files. Runtime validation comes from successful SDIOD probe, function enable, interrupt registration, frame transfers, RAM reads/writes, and clean state transitions among down/data/no-medium.
