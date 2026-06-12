# Research: sources/linux/drivers/crypto/caam/ctrl.c

## Purpose
This is the CAAM top-level controller driver. It discovers hardware topology, configures clocks and register access, initializes RNG state handles, exposes debugfs state, detects QI/JR capabilities, and populates child platform devices for job rings.

## Important APIs/Data Structures
- `run_descriptor_deco0()`: executes a descriptor directly on DECO0 without using JR/QI.
- `instantiate_rng()` / `deinstantiate_rng()`: manage RNG4 state handles and secure key generation.
- `kick_trng()`: programs TRNG entropy sampling and self-test thresholds.
- `caam_ctrl_rng_init()`: controller-level RNG bring-up sequence.
- `caam_probe()`: central probe path that maps registers, detects features, sets DMA mask, initializes debugfs/QI/RNG, and creates child devices.
- `struct caam_imx_data`: SoC-specific clock/page-0-access policy.

## Control Flow
Probe allocates `struct caam_drv_private`, detects i.MX/MC/OP-TEE environment, optionally enables clocks, maps controller registers, enumerates job ring child offsets from DT, derives endianness and pointer size, checks QI dependencies, sets up controller/deco/QI pointers, determines virtualization, programs DMA mask, computes hardware era, creates debugfs, optionally enables QI, verifies queue availability, detects blob support, initializes RNG state handles, logs device identity, and finally calls `devm_of_platform_populate()` so job ring devices probe separately. PM hooks save/restore page-0 state and rerun controller RNG initialization if the block loses power across suspend.

## Dependencies
- Internal CAAM modules: `intern.h`, `jr.h`, `desc_constr.h`, `debugfs.h`, optionally `qi.h`.
- DT/platform infrastructure, SoC matching, clocks, IOMMU, FSL MC interfaces.
- Register definitions from `regs.h`.

## Integration Points
- Owns the global `caam_dpaa2` flag exported through `ctrl.h`.
- Supplies `struct caam_drv_private` used by debugfs, RNG, JR, and QI code.
- Creates the parent device state consumed later by `jr.c` children.

## Risks
- Probe logic is highly platform-conditional; OP-TEE, MC firmware, virtualization, and page-0 access all alter behavior.
- RNG instantiation retries rely on entropy tuning and hardware status interpretation; failures abort probe.
- Direct DECO execution bypasses the normal JR path, so register sequencing must remain exact.

## Test/Build Signals
- Uses `module_platform_driver(caam_driver)`.
- Emits strong probe-time signals such as device ID, era, job ring count, QI presence, and RNG instantiation logs.
- PM support is wired through `DEFINE_SIMPLE_DEV_PM_OPS`.
