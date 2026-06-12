# Research: sources/linux/drivers/accel/amdxdna/aie2_pci.h

## Purpose
- Defines the AIE2 backend contract: register-index enums, BAR-address macros, firmware-feature descriptors, device-private configuration tables, and the main `amdxdna_dev_hdl` state container used across the AIE2 implementation.

## Important APIs/Data Structures
- Address and register macros: `SMU_REG()`, `SRAM_GET_ADDR()`, `PSP_REG_BAR()`, `PSP_REG_OFF()`, `MBOX_SIZE()`, `AIE2_SRAM_OFF()`, `AIE2_MBOX_OFF()`.
- Main state structures: `struct amdxdna_dev_hdl`, `struct amdxdna_dev_priv`, `struct amdxdna_hwctx_priv`, `struct aie_metadata`, `struct dpm_clk_freq`, `struct rt_config`.
- Capability and compatibility descriptors: `enum aie2_fw_feature`, `struct aie2_fw_feature_tbl`, `AIE2_FEATURE_ON()`, `AIE2_ALL_FEATURES`.
- Exported driver hooks include runtime-config, firmware query, mailbox-message, hardware-context, command-submission, PM, SMU, and PSP entry points.

## Control Flow
- There is no executable flow in the header; it shapes the control flow of the `.c` files by defining how they locate BAR-mapped registers, represent firmware metadata, and store hardware-context or feature state.
- The `amdxdna_dev_hdl` layout is especially important because most AIE2 source files share and mutate it during init, power management, mailbox messaging, and command execution.

## Dependencies
- Pulls in DRM UAPI types, semaphore support, mailbox declarations, and AIE2 message-private definitions.
- Its declarations are consumed by `aie2_pci.c`, `aie2_pm.c`, `aie2_psp.c`, `aie2_smu.c`, the NPU register-table files, and message or context helpers.

## Integration Points
- Serves as the shared ABI between the generic AMD XDNA PCI layer and the AIE2-specific implementation files.
- The per-device `amdxdna_dev_priv` records in `npu1_regs.c`, `npu4_regs.c`, `npu5_regs.c`, and `npu6_regs.c` are instances of contracts defined here.

## Risks
- Small changes to register-index enums or offset macros can silently redirect MMIO to the wrong BAR or register window.
- `struct amdxdna_dev_hdl` is cross-cutting state; field reordering or semantic drift can break multiple translation units at once.

## Test/Build Signals
- Build signals: every AIE2 source file must compile against the same enums, struct fields, and function prototypes.
- Runtime signals: correct BAR selection, firmware feature detection, and consistent hardware-context state all depend on this header matching the hardware tables.
