# Research: sources/linux/drivers/mmc/host/cavium.h

## Purpose

`cavium.h` is the shared interface and register definition header for the Cavium OCTEON and ThunderX MMC drivers. It defines host and slot state structures, register-offset macros, hardware bitfields, command/response translation support structures, frontend hook contracts, and prototypes exported from the shared core.

## Important APIs and Data Structures

- `CAVIUM_MAX_MMC` caps the shared controller at four slots.
- `MIO_EMM_*` and `MIO_EMM_DMA_*` macros compute register offsets from `struct cvm_mmc_host` fields, allowing OCTEON and ThunderX frontends to share code while using different base offsets.
- `struct cvm_mmc_host` contains device/MMIO pointers, register offsets, system frequency, current request, SG iterator, DMA feature flags, IRQ-lock settings, shared-power state, slot arrays, child platform devices, and frontend function pointers for bus locking, interrupt enable, power, and DMA fixups.
- `struct cvm_mmc_slot` contains the per-slot `mmc_host`, common host pointer, selected clock, cached switch/RCA registers, sampling delay counts, and hardware bus ID.
- `struct cvm_mmc_cr_type` and `struct cvm_mmc_cr_mods` support command/response type XOR calculation in the shared core.
- Prototypes expose `cvm_mmc_interrupt()`, `cvm_mmc_of_slot_probe()`, `cvm_mmc_of_slot_remove()`, and `cvm_mmc_irq_names[]`.

## Control Flow

This header has no executable control flow, but it shapes control flow by defining the frontend-to-core contract. Frontend probes allocate and fill `struct cvm_mmc_host`, set register offsets and hooks, then call `cvm_mmc_of_slot_probe()` for each slot. The shared core uses the register macros and bitfields to program switches, commands, DMA, interrupts, responses, watchdogs, sampling, and buffers. IRQ registration in frontends names vectors using `cvm_mmc_irq_names[]` and targets `cvm_mmc_interrupt()`.

## Dependencies

- Kernel headers for bit operations, clocks, GPIO consumers, MMIO access, MMC host structures, OF support, scatterlists, and semaphores.
- The implementation depends on `linux/bitfield.h` in `cavium.c` for the masks defined here.
- Frontend drivers must supply architecture or PCI/platform-specific register bases and offsets that make these macros valid.

## Integration Points

- Included by `cavium.c`, `cavium-octeon.c`, and `cavium-thunderx.c`.
- `slot[]` and `slot_pdev[]` arrays link common MMC slots with frontend-created child platform devices.
- Function pointers in `struct cvm_mmc_host` are the main abstraction between common MMC behavior and frontend hardware/SoC differences.
- Bitfields encode the hardware ABI for DMA FIFO commands, command issue, external DMA, DMA config, interrupt causes, response status, sampling delays, and switch settings.

## Risks

- Register macros rely on `x->reg_off` and `x->reg_off_dma`; incorrect offsets silently target wrong registers.
- Several bitfield masks use 64-bit fields, and mixing `GENMASK` and `GENMASK_ULL` must preserve intended width.
- Hook pointers in `struct cvm_mmc_host` are assumed valid by the shared core for bus acquisition, release, and interrupt enable.
- `CAVIUM_MAX_MMC` bounds arrays in multiple frontends; child iteration must not exceed this limit.
- The comment typo in "Protoypes" is harmless but indicates this is a low-level hardware ABI header where even small edits should be reviewed against both frontends.

## Test and Build Signals

- Header build validation comes from compiling all three Cavium sources together.
- Sparse or compiler warnings around pointer types, 64-bit field preparation, and missing hook initialization are important signals.
- Frontend runtime failures such as bad interrupt enables, broken DMA, or slot switching often trace back to mismatched register offsets or bitfield definitions in this header.
- Tests should compile both OCTEON and ThunderX paths when possible because each uses different `reg_off` and `reg_off_dma` values.
