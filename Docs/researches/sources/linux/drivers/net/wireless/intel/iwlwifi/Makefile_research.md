# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/Makefile

## Purpose
This Makefile composes the top-level `iwlwifi` module, selects bus, firmware, debug, configuration-table, and op-mode objects based on Kconfig symbols, and descends into op-mode/test subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_IWLWIFI) += iwlwifi.o` defines the common module.
- `iwlwifi-objs` contains common objects such as `iwl-io.o`, `iwl-drv.o`, `iwl-debug.o`, `iwl-nvm-utils.o`, `iwl-utils.o`, `iwl-phy-db.o`, and `iwl-nvm-parse.o`.
- PCIe transport objects are added from `pcie/` and `pcie/gen1_2/`.
- Configuration objects are selected by op mode: DVM gets `cfg/1000.o`, `cfg/2000.o`, `cfg/5000.o`, and `cfg/6000.o`; MVM gets `cfg/7000.o`, `cfg/8000.o`, `cfg/9000.o`, `cfg/22000.o`, `cfg/ax210.o`, `cfg/bz.o`, `cfg/sc.o`, and RF fragments; MLD gets newer MAC/RF fragments.
- `iwlwifi-$(CONFIG_IWLWIFI_DEVICE_TRACING) += iwl-devtrace.o` and `iwlwifi-$(CONFIG_IWLWIFI_DEBUGFS) += fw/debugfs.o` gate optional diagnostics.

## Control Flow
There is no runtime control flow. Kbuild expands symbol-conditioned object lists into the final module and subdirectory traversal. The `iwlwifi-objs += $(iwlwifi-m)` line folds modular feature fragments into the main object list.

## Dependencies
- Driven by Kconfig symbols `IWLWIFI`, `IWLDVM`, `IWLMVM`, `IWLMLD`, `IWLMEI`, `IWLWIFI_KUNIT_TESTS`, `IWLWIFI_DEVICE_TRACING`, `IWLWIFI_DEBUGFS`, `ACPI`, and `EFI`.
- Adds `ccflags-y += -I$(src)` for local include resolution.
- Suppresses override-init warnings for `pcie/drv.o`.

## Integration Points
- The Makefile is the build hub connecting common code, PCIe transport, firmware support, configuration tables, op-mode modules (`dvm/`, `mvm/`, `mld/`), MEI support, and tests.
- Configuration table object selection determines which exported `iwl_mac_cfg` and `iwl_rf_cfg` symbols are available for PCI ID matching.
- Firmware support integrates ACPI, EFI, paging, smem, init, debugfs, PNVM, dump, and regulatory objects conditionally.

## Risks
- Missing a cfg object under the right op-mode symbol can leave PCI IDs without referenced configuration symbols.
- Duplicated objects such as `cfg/bz.o` and `cfg/sc.o` are used by more than one op mode; object list changes must avoid duplicate-link or missing-symbol issues.
- Conditional firmware support paths differ between MVM and MLD, so build coverage must include both.

## Test/Build Signals
- Build with `CONFIG_IWLWIFI` plus each of `CONFIG_IWLDVM`, `CONFIG_IWLMVM`, and `CONFIG_IWLMLD`.
- Include debugfs, tracing, ACPI, EFI, and KUnit variants to exercise optional object paths.
- Linker errors involving `iwl_*_cfg` symbols are strong signals that cfg object selection is wrong.
