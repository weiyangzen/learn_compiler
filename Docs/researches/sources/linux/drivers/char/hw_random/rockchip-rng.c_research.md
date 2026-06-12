# Research: sources/linux/drivers/char/hw_random/rockchip-rng.c

## Purpose
Supports multiple Rockchip RNG IP generations behind a single runtime-PM-aware platform driver: the RK3568 TRNG block, the newer RKRNG block used by RK3576-class parts, and the standalone TRNGv1 block in RK3588. The driver selects per-SoC init/read/cleanup methods and quality values from match data.

## Important APIs/Data Structures
- `struct rk_rng`: hwrng instance, MMIO base, clock bulk array, SoC ops, and device pointer.
- `struct rk_rng_soc_data`: per-SoC function table plus quality and reset policy.
- SoC-specific methods: `rk3568_rng_init/read/cleanup`, `rk3576_rng_init/read`, `rk3588_rng_init/read/cleanup`.
- Helpers: `rk_rng_enable_clks()`, `rk_rng_write_ctl()`, `rk_rng_readl()/writel()`.

## Control Flow
- Probe allocates state, selects `soc_data` from DT, maps registers, acquires clocks, acquires reset control (strict or optional), resets hardware, sets up runtime PM autosuspend, and registers the hwrng.
- Runtime resume calls SoC-specific init; runtime suspend calls SoC-specific cleanup.
- RK3568 flow programs sample count, enables oscillator rings, starts a collection, polls for completion, and copies up to 32 bytes from `TRNG_RNG_DOUT`.
- RK3576 flow requests TRNG data via `RKRNG_CTRL_REQ_TRNG`, polls `RKRNG_STATE_TRNG_RDY`, clears the ready bit, and copies 32 bytes.
- RK3588 flow validates version, waits for seeded status, configures auto-reseed, then for each read clears ISTAT, requests 256-bit output, polls `RAND_RDY`, copies register data, clears status, and stops generation.

## Dependencies
- Platform bus, OF match data, clock bulk API, reset control, runtime PM, MMIO polling.
- Hardware-specific DT compatibles choose behavior.

## Integration Points
- OF compatibles: `rockchip,rk3568-rng`, `rockchip,rk3576-rng`, `rockchip,rk3588-rng`.
- Registers a quality of `900` or `999` depending on measured IP behavior.

## Risks
- SoC behavior differences are large; incorrect match data would misprogram the block.
- Read paths cap output to 32 bytes and depend on hardware poll timeouts; timeout handling returns hard errors.
- Version check message in `rk3588_rng_init()` prints `TRNG_V1_VERSION` instead of the expected version code constant, which weakens diagnostics.

## Test/Build Signals
- Build requires PM, bulk clock, and reset APIs used here.
- Runtime signals are mostly probe-time errors from clock/reset/PM setup and timeout logs such as `timed out waiting for data` or `wrong trng version`.
