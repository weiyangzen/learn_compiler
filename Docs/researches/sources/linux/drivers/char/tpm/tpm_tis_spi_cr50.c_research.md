# Research: sources/linux/drivers/char/tpm/tpm_tis_spi_cr50.c

## Purpose
- Implements Cr50-specific timing, wakeup, and flow-control behavior for TPM 2.0 devices exposed over SPI.
- Builds on the generic SPI TIS transport but adds sleep/wake handling and optional IRQ confirmation logic.

## Important APIs and Data Structures
- `struct cr50_spi_phy` extends `struct tpm_tis_spi_phy` with mutex-protected access timing state and IRQ confirmation bookkeeping.
- `cr50_spi_flow_control()` replaces the generic flow-control loop with Cr50-specific timeout handling.
- `cr50_ensure_access_delay()` and `cr50_wake_if_needed()` enforce minimum time between accesses and explicit wakeup transactions after long idle periods.
- `tpm_tis_spi_cr50_transfer()` wraps the generic SPI transfer helper with timing enforcement.
- `cr50_spi_probe()` allocates the transport object, optionally requests an IRQ, initializes the generic SPI path, prints the firmware version, and applies firmware-power-managed flags.

## Control Flow
- Probe allocates the Cr50 PHY, installs the Cr50 flow-control callback, seeds wake/access timing state, optionally requests an IRQ, then delegates common registration to `tpm_tis_spi_init()`.
- Before each transfer, the wrapper enforces a minimum delay since the last access and, if needed, asserts chip select briefly to wake the device before sending data.
- If an IRQ was requested, early accesses use a confirmation phase to decide whether the ready IRQ is trustworthy; otherwise the driver permanently falls back to delay-based pacing.
- Resume resets the wake deadline and then defers to `tpm_tis_resume()`.

## Dependencies
- Depends on the generic SPI TIS helper layer, completions, optional IRQs, PM support, and device-property parsing.
- Uses the TIS register helpers to read a Cr50 firmware-version string from a vendor register.

## Integration Points
- Selected indirectly through SPI or OF matching in `tpm_tis_spi_main.c` by calling `cr50_spi_probe()`.
- Reuses the generic `tpm_tis_spi_transfer()` implementation for actual wire transfers after injecting Cr50-specific timing policy.

## Risks
- Timing policy is jiffies-based and intentionally heuristic; incorrect delay tuning can cause missed wakeups or unnecessary latency.
- The IRQ confirmation state machine is subtle and only resolves after multiple attempts.
- Because the file layers on top of the generic SPI transport, bugs can arise from interactions between Cr50 pacing and generic flow-control assumptions.

## Test/Build Signals
- Build signal: only active when `CONFIG_TCG_TIS_SPI_CR50` is enabled and linked into the generic SPI stack.
- Runtime signal: logs report firmware version, IRQ confirmation success, or fallback to delay-based operation.
- Fault signal: flow-control timeouts, missing ready IRQs, or repeated wakeup delays are the main observable transport issues.
