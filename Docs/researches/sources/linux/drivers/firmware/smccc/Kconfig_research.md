# Research: sources/linux/drivers/firmware/smccc/Kconfig

## Purpose
This Kconfig file defines Arm SMCCC firmware discovery support and optional SoC bus registration for SMCCC `ARCH_SOC_ID`.

## Important APIs/Data Structures
The symbols are `HAVE_ARM_SMCCC`, `HAVE_ARM_SMCCC_DISCOVERY`, and `ARM_SMCCC_SOC_ID`. Discovery depends on `ARM_PSCI_FW` and defaults to enabled. SoC ID support depends on discovery, defaults to enabled, and selects `SOC_BUS`.

## Control Flow
Kconfig enables common SMCCC discovery objects when PSCI firmware can discover SMCCC v1.1+ support. If SoC ID support is enabled, an additional module/init path registers SoC identity information from SMCCC v1.2+ firmware.

## Dependencies
The file depends on PSCI firmware support and SoC bus support. Runtime behavior also depends on PSCI calling `arm_smccc_version_init()` with a valid conduit and SMCCC firmware reporting architecture features.

## Integration Points
The corresponding Makefile builds `smccc.o` and `kvm_guest.o` for discovery, and `soc_id.o` for SoC bus registration. Other subsystems consume exported SMCCC version/conduit/hypervisor/SoC helpers.

## Risks
Discovery is tied to PSCI support; platforms using SMCCC without PSCI discovery may not get these helpers initialized. Default-enabling SoC ID is harmless when firmware reports unsupported, but bad firmware return values can cause SoC registration to fail.

## Test/Build Signals
Build signal is inclusion of `smccc.o`, `kvm_guest.o`, and optionally `soc_id.o`. Runtime signals include SMCCC version logs from PSCI, optional `smccc_trng` platform device registration, KVM hypervisor service detection, and SoC bus attributes when `ARCH_SOC_ID` is implemented.
