# Research: sources/linux/drivers/scsi/qla4xxx/ql4_nvram.c

## Purpose
`ql4_nvram.c` implements low-level serial EEPROM/NVRAM access and hardware semaphore helpers for qla4xxx adapters. It bit-bangs FM93C56A-compatible read commands through the adapter NVRAM register, validates the NVRAM checksum, and provides semaphore lock/unlock primitives used to coordinate access to shared firmware, flash, NVRAM, and hardware resources.

## Important APIs/Data Structures
Public APIs are `rd_nvram_word()`, `rd_nvram_byte()`, `qla4xxx_is_nvram_configuration_valid()`, `ql4xxx_sem_spinlock()`, `ql4xxx_sem_unlock()`, and `ql4xxx_sem_lock()`. Internal helpers include `eeprom_cmd()`, `eeprom_size()`, `eeprom_no_addr_bits()`, `eeprom_no_data_bits()`, `fm93c56a_select()`, `fm93c56a_cmd()`, `fm93c56a_deselect()`, `fm93c56a_datain()`, and `eeprom_readword()`.

The file operates mainly on `struct scsi_qla_host`, especially `ha->eeprom_cmd_data`, `ha->hardware_lock`, and register access macros such as `isp_nvram(ha)` and `isp_semaphore(ha)`. Constants for EEPROM command bits, data bits, address bits, and chip sizes come from `ql4_nvram.h`.

## Control Flow
NVRAM word reads select the EEPROM, clock out a read command and address bit by bit, clock in 16 data bits from the DI line, then deselect the EEPROM. Byte reads translate a byte offset to a half-word offset, read the word, convert from little endian, and return either the low or high byte.

Configuration validation holds `hardware_lock`, sums all EEPROM words up to the chip-family-specific size, and reports success only when the 16-bit checksum sum is zero. Semaphore spinlock writes the requested mask and code to the semaphore register once per second for up to 30 seconds, checking the returned ownership bits after each write. The non-spinning lock performs one attempt, and unlock writes the mask back to clear ownership.

## Dependencies
The file depends on `ql4_def.h`, `ql4_glbl.h`, `ql4_dbg.h`, `ql4_inline.h`, and EEPROM constants from `ql4_nvram.h`. It uses MMIO accessors, microsecond and second sleeps, spinlocks, chip predicates, and driver return constants. Higher-level flash/NVRAM locking macros or functions are defined outside this file but are built on these semaphore helpers.

## Integration Points
`ql4_init.c` uses `rd_nvram_word()` to read external hardware configuration and model strings after taking flash and NVRAM locks. It calls `qla4xxx_is_nvram_configuration_valid()` before configuring hardware from EEPROM. Semaphore helpers support resource locks such as driver, NVRAM, flash, and PHY/GPIO access used by initialization and reset paths.

## Risks
The EEPROM protocol is timing and bit-order sensitive. Changes to clock sequencing, address-bit count, or data-bit interpretation can make all NVRAM reads invalid. `rd_nvram_word()` requires `hardware_lock` to be held by the caller, while checksum validation takes the lock itself; mixing those assumptions can deadlock or race. Semaphore helpers rely on chip-specific masks where the upper word is a write mask and the lower ownership bits are read back; wrong masks can fail to lock or unlock shared resources. The 30-second spinlock path sleeps, so it must not be used in atomic context.

## Test/Build Signals
Build signals include successful compilation with the register macros and EEPROM constants. Runtime signals include a zero checksum on known-good EEPROM, correct model and external hardware configuration reads, successful flash/NVRAM semaphore acquisition and release, and clean failure after timeout when a semaphore is held by another function or firmware agent.
