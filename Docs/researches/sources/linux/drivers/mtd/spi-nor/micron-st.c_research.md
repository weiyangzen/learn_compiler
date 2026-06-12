# Research: sources/linux/drivers/mtd/spi-nor/micron-st.c

## Purpose

`micron-st.c` registers Micron and ST SPI NOR parts and implements shared manufacturer behavior for status, 4-byte addressing, Octal DTR switching, multi-die erase setup, and Micron/ST flag-status-register readiness. It exports two manufacturer descriptors, `spi_nor_micron` and `spi_nor_st`, both using the same fixup set.

## Important APIs/Data Structures

- Manufacturer-private flag `USE_FSR` enables the Flag Status Register readiness path.
- Local opcodes cover Micron die erase, read/clear FSR, Micron DTR read, volatile any-register read/write, and CFR0V/CFR1V register addresses.
- `micron_st_nor_octal_dtr_en()` writes dummy cycles and enables Octal DTR in volatile registers, then validates with an 8D-8D-8D ID read.
- `micron_st_nor_octal_dtr_dis()` writes the default Extended SPI mode and dummy-cycle reset while still in Octal DTR, then validates with a 1-1-1 ID read.
- `micron_st_nor_two_die_late_init()` and `_four_die_late_init()` set die erase opcode, die count, and force 4-byte address mode for multi-die erase.
- `mt35xu512aba_post_sfdp_fixup()` adds missing Octal DTR read/program settings, command extension, RDSR timing, and disables quad enable.
- `mt25qu512a_post_bfpt_fixup()` clears 16-bit status-register behavior.
- `micron_st_nor_read_fsr()`, `micron_st_nor_clear_fsr()`, and `micron_st_nor_ready()` add FSR-aware readiness and error clearing.
- `micron_nor_parts[]` covers MT35 octal parts; `st_nor_parts[]` covers many legacy M25/N25/MT25 entries with sizes, flags, no-SFDP flags, FSR flags, and fixups.

## Control Flow

The core matches either Micron or ST parts and invokes the shared default init, which enables lock support, clears 16-bit status-register assumptions, and disables quad-enable by default. SFDP parsing may apply post-BFPT or post-SFDP fixups for affected parts. Late init installs FSR readiness when `USE_FSR` is set, supplies a WREN+EN4B/EX4B address-mode method if SFDP did not, and installs the Octal DTR mode switch. Multi-die late fixups immediately enter 4-byte address mode so die erase can address each die.

During program/erase waits, `core.c` calls `params->ready` when set. `micron_st_nor_ready()` combines standard SR readiness with FSR readiness, logs erase/program/protection errors, clears FSR, sends write-disable after errors, and returns `-EIO` for failed operations.

## Dependencies

The file depends on `linux/mtd/spi-nor.h`, `core.h`, SPI memory operation macros, and helpers from `core.c` for register protocols, write-enable/disable, 4-byte mode, read ID, read status, volatile register writes, and read/program settings.

## Integration Points

- `spi_nor_micron` and `spi_nor_st` are both included in the core manufacturer list.
- The FSR ready hook integrates into the generic wait loop through `params->ready`.
- Octal DTR callbacks integrate with `spi_nor_set_octal_dtr()` during init, suspend, resume, and restore paths.
- Multi-die metadata feeds chip/die erase handling in `core.c`.
- Lock and volatile I/O mode flags influence MTD lock setup and stateful mode switching.

## Risks

- FSR handling is critical for data integrity; ignoring FSR program/erase failures would let corrupted writes appear successful.
- Some controllers return `-EOPNOTSUPP` for low-level FSR reads; the code falls back to SR readiness, which reduces error visibility.
- Multi-die late init changes address mode early; failures or broken reset wiring can affect boot-time assumptions.
- Octal DTR enable/disable writes adjacent register bytes because 1-byte DTR transactions are not allowed; incorrect defaults can leave volatile registers altered.
- Shared Micron/ST fixups are broad; new parts may need opt-outs if they use different quad, FSR, or mode-switch behavior.

## Test/Build Signals

- Build should resolve both manufacturer exports and all fixup hooks.
- Runtime tests for `USE_FSR` parts should inject or observe program/erase/protection errors and confirm FSR is cleared and write-disable is issued.
- Multi-die erase tests should confirm die-count geometry and `SPINOR_OP_MT_DIE_ERASE` behavior.
- Octal DTR hardware tests should verify ID reads before/after mode switching and memory reads/writes in 8D-8D-8D mode.
