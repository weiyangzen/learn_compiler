# Research: sources/linux/drivers/scsi/nsp32.h

## Purpose
`nsp32.h` is the register, model, protocol, and state-definition header for the NinjaSCSI-32Bi/UDE PCI/CardBus driver. It gives `nsp32.c`, `nsp32_io.h`, and optional debug code a shared contract for device IDs, ASIC register offsets, bit fields, SCSI bus phases, DMA table layout, target/LUN state, and host-private data.

## Important APIs/Data Structures
- PCI IDs and `MODEL_*` constants identify supported Workbit, I-O DATA, KME, Logitec, and Melco boards.
- Register macros define normal and indexed ASIC registers such as `IRQ_CONTROL`, `TRANSFER_CONTROL`, `SCSI_BUS_MONITOR`, `SCSI_EXECUTE_PHASE`, `SGT_ADR`, `MISC_WR`, and `SERIAL_ROM_CTL`.
- Bus phase macros combine raw monitor bits into `BUSPHASE_COMMAND`, `BUSPHASE_DATA_IN`, `BUSPHASE_MESSAGE_IN`, and related states.
- `nsp32_sgtable` and `nsp32_sglun` define packed little-endian DMA scatter-gather records with `SGTEND`.
- `nsp32_autoparam` describes the coherent Auto Parameter block consumed by the ASIC.
- `nsp32_lunt`, `nsp32_target`, `nsp32_sync_table`, and `nsp32_hw_data` hold per-LUN command/SG state, per-target SDTR state, sync-speed table rows, and full host state.
- `nsp32_cmd_priv` and `nsp32_priv()` define per-command private status storage.

## Control Flow
The header has no executable control flow beyond `nsp32_priv()`, but it shapes every driver path. Probe uses the model IDs, `nsp32_hw_data`, DMA sizes, and timing constants. Queueing and interrupts use bus-phase and AutoSCSI execution bits to decide phase transitions. SG setup and Auto Parameter programming use the packed structures and little-endian typedefs. EEPROM bit-banging uses `SERIAL_ROM_CTL` bits.

## Dependencies
The header assumes Linux kernel integer types, SCSI constants such as `SG_ALL`, command-private APIs, PCI device IDs, `BIT()`, DMA address types, spinlocks, and SCSI command/host declarations are available through the including C file's includes.

## Integration Points
`nsp32.c` is the primary consumer. `nsp32_io.h` depends on register offsets like `INDEX_REG`, `DATA_REG_LOW`, `FIFO_DATA_LOW`, and `NSP32_MMIO_OFFSET`. `nsp32_debug.c` depends on bus phase and AutoSCSI bit names. The SCSI mid-layer integration is represented by `struct scsi_cmnd`, `struct Scsi_Host`, command-private state, and SG sizing.

## Risks
- Many register constants are hardware-specific and have write/read aliasing; misuse can clear interrupts or alter state unexpectedly.
- `NSP32_SG_TABLE_SIZE` is derived from `NSP32_SG_SIZE`, `MAX_TARGET`, and `MAX_LUN`; layout mismatches with allocation code would corrupt DMA state.
- `MAX_LUN` is 8 with an explicit SPI-3 caveat, so modern large-LUN assumptions are unsupported.
- The static `nsp32_model[]` array in a header can create duplicate definitions if included from multiple compilation units in the same object build pattern.

## Test/Build Signals
Compile success requires all macros referenced by `nsp32.c`, `nsp32_io.h`, and `nsp32_debug.c` to resolve. Runtime validation is indirect: correct device matching, stable register access, SG DMA programming, SDTR negotiation output, and successful AutoSCSI interrupt decoding indicate the header contract matches the hardware.
