# Research: sources/linux/drivers/edac/bluefield_edac.c

## Purpose
This file implements a polling EDAC driver for Mellanox/NVIDIA BlueField memory controllers. It reads EMI ECC registers either directly or through secure monitor calls, queries DIMM inventory from firmware, and reports CE/UE events through the EDAC memory-controller interface.

## Important APIs/data structures
- `struct bluefield_edac_priv`: per-controller private data containing the EMI base, DIMM rank counts, DIMM count, and secure-register-access configuration.
- `smc_call1()`: wrapper for one-argument SMC calls, used for DIMM information retrieval.
- `secure_readl()/secure_writel()`: Silicon Provider service helpers for secure register access when the `sec_reg_block` property is present.
- `bluefield_edac_readl()/bluefield_edac_writel()`: access abstraction that chooses MMIO or SMC-backed register reads/writes.
- `bluefield_gather_report_ecc()`: latches last-error details, validates that the latched syndrome matches the requested CE/UE class, derives the DIMM index, and calls `edac_mc_handle_error()`.
- `bluefield_edac_init_dimms()`: queries firmware for each slot’s size/type/package width/rank count and fills `dimm_info`.

## Control flow
- `bluefield_edac_mc_probe()` obtains DIMM count and EMI resources, allocates a one-layer slot-based `mci`, and decides whether secure register access is required by checking the `sec_reg_block` property.
- If secure access is requested, probe validates the Silicon Provider service version before allowing the driver to continue; otherwise it maps the MMIO resource directly.
- Probe populates `mci` capability fields, installs `bluefield_edac_check()` as the polling callback, initializes DIMMs from SMC data, registers the controller with EDAC, and sets `edac_op_state = EDAC_OPSTATE_POLL`.
- `bluefield_edac_check()` reads the ECC count register, splits single- and double-bit counters, gathers detailed context for each non-zero class, and then clears the corresponding EMI error bits.
- `bluefield_gather_report_ecc()` triggers the hardware latch, verifies the syndrome class, reads additional info and 64-bit error address registers, picks a DIMM from rank information, and submits the event with PFN and page offset.
- Remove simply unregisters the `mci` and frees it.

## Dependencies
- ARM SMCCC/firmware interface for both DIMM inventory and optional secure EMI register access.
- ACPI/platform-device matching via the `MLNXBF08` HID and generic platform resources.
- EDAC core APIs and generic page helpers like `PFN_DOWN()` and `offset_in_page()`.

## Integration points
- DIMM topology is firmware-owned: the driver trusts `MLXBF_SIP_GET_DIMM_INFO` for slot size, type, package width, and rank count.
- Register access method is selected by platform description rather than a build-time option, making ACPI/device properties part of the runtime contract.
- The driver suppresses error polling when all slots are empty by setting `mci->edac_cap = EDAC_FLAG_NONE`.

## Risks
- If firmware reports incorrect DIMM ranks, `ecc_dimm` derivation can attribute errors to the wrong slot.
- Secure access support depends on a minimum Silicon Provider service revision; platforms that advertise secure registers without the required SMCs fail probe.
- The code latches and reports only the most recent event details even if the aggregate error counter is larger.
- The driver is poll-only, so event visibility depends on poll interval and persistence of hardware counters.

## Test/build signals
- Built as a `module_platform_driver()` with ACPI match table support.
- Successful probe requires either a valid MMIO resource or a valid secure-reg property plus SMC support, and a sane DIMM-count property.
- No dedicated unit-test hooks exist; practical validation is observing EDAC log/counter updates under ECC faults and checking DIMM sysfs population.
