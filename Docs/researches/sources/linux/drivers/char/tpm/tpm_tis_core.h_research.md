# Research: sources/linux/drivers/char/tpm/tpm_tis_core.h

## Purpose
- Declares the shared TIS register definitions, per-chip state, PHY abstraction, and exported common-driver helpers.
- Forms the contract between `tpm_tis_core.c` and wrapper transports such as MMIO, I2C, SPI, and SynQuacer.

## Important APIs and Data Structures
- `enum tis_access`, `enum tis_status`, `enum tis_int_flags`, and the `TPM_*()` register macros encode the TIS register model.
- `struct tpm_tis_data` stores chip pointer, vendor ID, locality tracking, IRQ state, waitqueues, phy ops, timing windows, and quirk flags.
- `struct tpm_tis_phy_ops` defines the required transport callbacks: `read_bytes`, `write_bytes`, and optional `verify_crc`.
- Inline helpers such as `tpm_tis_read8()`, `tpm_tis_read32()`, `tpm_tis_write8()`, and `tpm_tis_verify_crc()` adapt transport callbacks into typed register access.
- Declares `tpm_tis_core_init()`, `tpm_tis_remove()`, and `tpm_tis_resume()`.

## Control Flow
- Wrapper drivers allocate a transport-specific object embedding `struct tpm_tis_data`, populate `phy_ops`, and call `tpm_tis_core_init()`.
- The inline accessors route all later protocol activity through the transport-specific PHY implementation.

## Dependencies
- Depends on `tpm.h` for core TPM types and constants.
- Some definitions are conditionally meaningful only on x86, such as CLKRUN support and `is_bsw()`.

## Integration Points
- Used by all TIS-family wrapper drivers in this subset, including MMIO, native I2C, SPI, Cr50 SPI helpers, and SynQuacer.
- The `verify_crc` hook is the extension point used by transports like native I2C that support out-of-band CRC registers.

## Risks
- The header centralizes magic values for many buses; incorrect edits can break multiple transports at once.
- `struct tpm_tis_data` is a shared ABI inside the subsystem, so layout and field semantics matter to every wrapper driver.

## Test/Build Signals
- Build signal: any mismatch between wrapper PHY implementations and this header will fail compilation immediately.
- Review signal: the presence of both timeout macros and IRQ/locality fields highlights the scope the common core expects wrapper drivers to support.
