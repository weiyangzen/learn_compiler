# Research: sources/linux/drivers/char/tpm/tpm_tis_i2c.c

## Purpose
- Implements the native TIS-over-I2C transport described by the TPM 2.0 PTP specification.
- Adapts I2C register mapping, guard-time requirements, and CRC validation so the common TIS core can operate unchanged.

## Important APIs and Data Structures
- `struct tpm_tis_i2c_phy` embeds `struct tpm_tis_data` plus I2C-specific guard-time state and an I/O buffer.
- `tpm_tis_i2c_address_to_register()` maps TIS register offsets to the native I2C register layout.
- `tpm_tis_i2c_read_bytes()` and `tpm_tis_i2c_write_bytes()` implement the PHY callbacks with retry and chunking logic.
- `tpm_tis_i2c_verify_crc()` checks the TPM-provided CRC register against a host-computed CRC-CCITT.
- `tpm_tis_i2c_init_guard_time()` reads interface capabilities and derives mandatory inter-transfer delays.

## Control Flow
- Probe allocates the PHY object and scratch buffer, enables default cancellation semantics, reads guard-time capabilities, selects locality 0, enables CRC generation, and calls `tpm_tis_core_init()` with no IRQ.
- Read and write operations translate the logical TIS address into the native I2C register, then perform one or more I2C transfers with mandatory guard-time sleeps.
- Reads run a register-specific sanity check that rejects values with bits that must read as zero set unexpectedly.

## Dependencies
- Depends on I2C core APIs, CRC-CCITT support, and the shared TIS core/header.
- Uses the TPM core only indirectly through `tpm_tis_core_init()` and the resulting common ops.

## Integration Points
- Registers as `tpm_tis_i2c` with DT matches for Infineon, Nuvoton, and generic native I2C TIS devices.
- Supplies a `verify_crc` PHY hook, which the common TIS core will invoke for command and response validation.

## Risks
- This transport assumes exclusive use of locality 0 and ignores higher-locality addressing.
- Correctness depends heavily on guard-time interpretation and zero-bit sanity checks; overly strict checks could reject a marginal but working implementation.
- There is no IRQ support in this file, so all waiting is polling-based through the common core.

## Test/Build Signals
- Build signal: I2C module registration and PM reuse through `tpm_tis_resume`.
- Runtime signal: successful probe requires interface-capability reads, locality select, CRC enable, and common-core initialization to all succeed.
- Fault signal: CRC mismatch or register sanity-check failures surface as `-EIO` from the common send/receive path.
