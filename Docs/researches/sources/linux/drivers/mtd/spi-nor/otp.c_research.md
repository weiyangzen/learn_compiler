# Research: sources/linux/drivers/mtd/spi-nor/otp.c

## Purpose

`otp.c` implements SPI NOR one-time-programmable user-protection-region support for flashes whose OTP areas are exposed as security registers. It provides low-level security-register read/write/erase/lock helpers and maps them onto MTD user-protection callbacks when a flash supplies OTP operations.

## Important APIs/Data Structures

- Low-level exported helpers: `spi_nor_otp_read_secr()`, `spi_nor_otp_write_secr()`, `spi_nor_otp_erase_secr()`, `spi_nor_otp_lock_sr2()`, and `spi_nor_otp_is_locked_sr2()`.
- MTD callback installers: `spi_nor_set_mtd_otp_ops()` wires `_get_user_prot_info`, `_read_user_prot_reg`, `_write_user_prot_reg`, `_lock_user_prot_reg`, and `_erase_user_prot_reg`.
- `struct spi_nor_otp_organization` supplies region length, base address, offset between regions, and number of regions.
- `struct spi_nor_otp_ops` supplies flash-specific read/write/lock/erase/is_locked methods.
- Internal translation helpers map contiguous MTD OTP offsets to physical security-register addresses and region indexes.

## Control Flow

Security-register read/write/erase temporarily override the normal memory opcodes, protocols, and dirmap descriptors, perform the OTP command, and then restore the original core state. Writes and erases issue write-enable and wait for ready. SR2 lock helpers map region indexes to lock bits, read CR/SR2, update a lock bit if needed, and write/check via the shared 16-bit configuration-register helper.

MTD OTP reads/writes first clamp or validate ranges, acquire the common SPI NOR lock with `spi_nor_prep_and_lock()`, reject writes to any locked region, split requests so they never cross a physical OTP region, and call the configured low-level ops. Erase and lock require full-region alignment. The installer refuses to wire callbacks when no OTP ops exist or when the region length is not a power of two.

## Dependencies

The file depends on Linux MTD types, math/log helpers, public SPI NOR definitions, and `core.h`. It calls shared core functions for memory I/O, write-enable, readiness waits, sector erase, CR reads, checked CR writes, and device prep/locking.

## Integration Points

- Manufacturer/part tables can place OTP organization and operation pointers into `params->otp`.
- `core.c` calls `spi_nor_set_mtd_otp_ops()` during MTD setup.
- MTD users interact through user-protection-region callbacks rather than direct SPI NOR APIs.
- The helper functions are suitable for GigaDevice/Winbond-style security registers; other vendors can provide different ops while reusing the MTD mapping layer.

## Risks

- Low-level helpers mutate `nor->read_opcode`, `program_opcode`, `erase_opcode`, protocols, and dirmap pointers temporarily; every path must restore state correctly.
- Writes are limited to one security-register page; callers must not assume multi-page programming inside one op.
- Locking is irreversible for OTP semantics and is based on SR2 lock-bit mapping that only supports three regions.
- MTD offset mapping assumes power-of-two region length, enforced at install time.
- Partial reads/writes are supported, but erase and lock require exact region alignment to avoid unintended OTP changes.

## Test/Build Signals

- Build validates the OTP prototypes declared in `core.h` and MTD callback signatures.
- Runtime tests should call MTD user-protection info/read/write/erase/lock callbacks on a supported flash and verify region boundaries.
- Lock tests should confirm writes and erases return `-EROFS` after region locking.
- Regression tests should confirm normal read/program/erase opcodes and dirmaps still work after OTP operations.
