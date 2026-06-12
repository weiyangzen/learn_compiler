# Research: sources/linux/drivers/char/hw_random/nomadik-rng.c

## Purpose
Implements a minimal AMBA-based hwrng driver for the ST-Ericsson Nomadik RNG block. It maps the device, enables its clock, and exposes 16 bits of entropy per read through the kernel hwrng framework.

## Important APIs/Data Structures
- Global `struct hwrng nmk_rng`: singleton device registration object.
- `nmk_rng_read()`: reads a 32-bit register at offset `+8`, returns the low 16 bits.
- `nmk_rng_probe()` / `nmk_rng_remove()`: AMBA lifecycle hooks.
- `nmk_rng_ids[]`: AMBA device ID table.

## Control Flow
- Probe enables the device clock with `devm_clk_get_enabled()`, claims AMBA regions, maps the MMIO area, stores the base pointer in `nmk_rng.priv`, and registers the shared `hwrng`.
- Reads ignore the `wait` parameter and always perform a single register fetch because the hardware already incurs a short internal delay between reads.
- Remove only releases AMBA regions; devm-managed mapping and clock teardown are automatic.

## Dependencies
- AMBA bus support, clock framework, MMIO helpers, and the hwrng core.
- No device tree path in this file; discovery is through AMBA IDs.

## Integration Points
- Registers as an `amba_driver` named `rng`.
- Uses a singleton `hwrng`, so the file assumes at most one Nomadik RNG exists per machine.

## Risks
- Global shared `nmk_rng` means concurrent multi-device support is intentionally absent.
- Returns only 2 bytes per read and does not advertise quality, so throughput and entropy assumptions are delegated to callers.
- If AMBA region acquisition succeeds but registration fails, cleanup depends on the explicit `amba_release_regions()` path.

## Test/Build Signals
- Successful probe requires AMBA ID match `0x000805e1`, a working clock, and MMIO mapping.
- Runtime behavior is simple: absence of logs usually means success; failures surface as clock or region-allocation errors.
