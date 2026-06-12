# Research: sources/linux/drivers/firmware/smccc/smccc.c

## Purpose
This file stores global Arm SMCCC discovery state, exposes helpers for SMCCC version/conduit/hypervisor UUID checks, probes TRNG and SoC ID architectural features, and registers a platform device for the SMCCC TRNG driver when available.

## Important APIs/Data Structures
Global state includes `smccc_version`, `smccc_conduit`, `smccc_trng_available`, `smccc_soc_id_version`, and `smccc_soc_id_revision`. Important exports are `arm_smccc_version_init()`, `arm_smccc_1_1_get_conduit()`, `arm_smccc_get_version()`, `arm_smccc_get_soc_id_revision()`, and `arm_smccc_hypervisor_has_uuid()`. `arm_smccc_get_soc_id_version()` is also provided for internal SoC ID use.

## Control Flow
PSCI calls `arm_smccc_version_init()` with the firmware-reported SMCCC version and conduit. The function stores state, probes TRNG availability, and, for SMCCC v1.2+ with a valid conduit, checks `ARM_SMCCC_ARCH_SOC_ID` support and queries version and revision values. Later, `smccc_devices_init()` registers `smccc_trng` if TRNG was detected.

## Dependencies
The file depends on Arm SMCCC invocation helpers, architecture random/TRNG probing, platform device registration, and PSCI-driven initialization. Hypervisor UUID conversion uses SMCCC result-to-UUID helpers.

## Integration Points
`psci.c` initializes this file. `kvm_guest.c` uses `arm_smccc_hypervisor_has_uuid()`. `soc_id.c` consumes SMCCC version and SoC ID values. The random driver stack can bind to the `smccc_trng` platform device.

## Risks
Before PSCI initialization, the version defaults to SMCCC v1.0 and conduit none, so consumers must tolerate unavailable discovery. `arm_smccc_hypervisor_has_uuid()` invokes a vendor hypervisor UID call and treats unsupported as false. SoC ID values are cached at init and depend on firmware returning nonnegative values.

## Test/Build Signals
Runtime signals include PSCI logging an SMCCC version, `smccc_trng` platform device registration when TRNG is available, KVM UUID discovery success under KVM, and SoC ID registration when firmware supports `ARCH_SOC_ID`. Build is controlled by `CONFIG_HAVE_ARM_SMCCC_DISCOVERY`.
