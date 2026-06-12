# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_reg.c

## Purpose
This file implements low-level register and internal-memory access for AIC94xx hardware. It abstracts memory-mapped versus I/O-port access, manages MBAR0 sliding windows, serializes window movement with a spinlock, and provides byte/word/dword/string register accessors.

## Important APIs/data structures
Public functions are `asd_read_reg_byte()`, `asd_read_reg_word()`, `asd_read_reg_dword()`, `asd_write_reg_byte()`, `asd_write_reg_word()`, `asd_write_reg_dword()`, `asd_read_reg_string()`, and `asd_write_reg_string()`. Internal helpers include raw `asd_read_*`/`asd_write_*`, sliding-window offset helpers `asd_mem_offs_swa/swc/swb()`, generated SWA/SWB/SWC read/write helpers from macros, `asd_move_swb()`, `__asd_read_reg_byte()`, and `__asd_write_reg_byte()`.

## Control flow
Raw reads/writes choose `inb/outb/inw/outw/inl/outl` for I/O-space adapters or `readb/writeb/readw/writew/readl/writel` for memory-mapped adapters, followed by memory barriers. Public register accessors assert the register is in the supported internal-address range, lock `asd_ha->iolock`, test whether the address falls inside SWA, SWB, or SWC, and either access the mapped window or move SWB by writing `PCI_CONF_MBAR0_SWB` before accessing it. String accessors hold the same lock while walking byte-by-byte through the requested range using internal byte helpers.

## Dependencies
The file depends on PCI config access, Linux I/O accessors, barriers, spinlocks, and register/window constants from `aic94xx_reg.h`. It uses adapter address-space state from `struct asd_ha_struct`, especially `iospace`, `io_handle[]`, and `iolock`.

## Integration points
Every hardware-facing module uses these accessors, including HWI initialization, DDB/SCB site helpers, interrupt handling, dump diagnostics, sequencer loading, and flash/OCM/SDS code. `asd_init_sw()` in `aic94xx_hwi.c` initializes the sliding-window bases and `MBAR0_SWB_SIZE` consumed here.

## Risks
Sliding SWB is global hardware state, so lock coverage is required around any access sequence that depends on a window position. Byte-string helpers avoid nested public locks by using internal helpers; callers must not bypass locking for multi-byte sequences. `BUG_ON()` for out-of-range registers will crash the kernel on bad constants or corrupted addresses. I/O-space mode masks offsets with `0xFF`, so it only supports the legacy windowed access assumptions.

## Test/build signals
Build signals include compilation for both MMIO and I/O-port capable configs. Runtime tests should exercise SWA, SWB, SWC, and out-of-window SWB movement; byte/word/dword access; string reads/writes crossing offsets; concurrent register users under IRQ/task context; and invalid register assertions in debug or fault-injection environments.
