# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_global_conf_regs.h

## Purpose
This auto-generated header defines the MMIO address space for the Gaudi `PSOC_GLOBAL_CONF` block. It is the central register inventory for PSOC-wide boot control, resets, interrupt status, firmware communication, pad configuration, ADC setup, and reset-controller selection.

## Important APIs/Data Structures
The file contains only `mmPSOC_GLOBAL_CONF_*` address macros.

Major register families:
- Retention/reset state: `NON_RST_FLOPS_*` and `COLD_RST_FLOPS_*`.
- Boot and PCIe lifecycle: `PCI_FW_FSM`, `BOOT_SEQ_*`, `SPI_MEM_EN`, `PRSTN`, `PCIE_EN`, `SPI_IMG_STS`, `PHY_STABLE`, `PRSTN_MASK`, `WD_MASK`, `RST_SRC`, and `BOOT_STATE`.
- Fault/interrupt status: `DIS_RAZWI_ERR`, `RAZWI`, `ADC`, `BOOT_SEQ_TO`, `TIMEOUT_INTR`, `COMB_TIMEOUT_INTR`, `PERIPH_INTR`, `COMB_PERIPH_INTR`, and `AXI_ERR_INTR`.
- Shared software-visible state: `SCRATCHPAD_0..31`, `SEMAPHORE_0..31`, `CPU_BOOT_STATUS`, `KMD_MSG_TO_CPU`, `SPL_SOURCE`, `I2C_*`, `TRACE_*`, and `TARGETID`.
- Memory repair and reset orchestration: `MEM_REPAIR_*`, `MASK_REQ`, `WD_RST_CFG_*`, `MNL_RST_CFG_*`, `PRSTN_RST_CFG_*`, `SW_ALL_RST*`, `SOFT_RST*`, `UNIT_RST_N*`, and `BTL_IMG`.
- IO and analog configuration: `PAD_1V8_CFG_0..89`, `PAD_3V3_CFG_0..11`, `PAD_1V8_INPUT_0..7`, `BNK3V3_MS`, `ADC_*`, `PAD_DEFAULT_0..102`, `PAD_SEL_0..6`, and `RST_CTRL_0..53`.

The breadth of the address map makes this header a hub rather than a leaf in the PSOC control plane.

## Control Flow
There is no C logic here. The implied system-level flow is:
1. Early boot code samples strap and state registers.
2. Firmware or driver code coordinates boot-sequence, PCIe, and reset-control registers.
3. Ongoing runtime code uses scratchpads, semaphores, interrupt/status, and debug registers for coordination.
4. Board-specific configuration code programs pads, ADC timing, and reset-controller selections.

That lifecycle is inferred from register naming, not from executable code in this header.

## Dependencies
- MMIO access helpers are required for all practical use.
- Field-safe use depends on pairing this file with `psoc_global_conf_masks.h`.
- Higher-level boot/reset logic must supply sequencing and locking because the header only provides raw addresses.

The header itself has no includes and no software abstractions.

## Integration Points
Most visible integration points are inferred but strong:
- PSOC bring-up, boot-selection, and PCIe enable flows.
- Host/firmware coordination through scratchpad and semaphore banks.
- Error reporting and interrupt service paths.
- Pad/ADC/board-initialization code.
- Reset-management code that fans out software, watchdog, and per-unit resets.

Within the listed files, its tightest coupling is to `psoc_global_conf_masks.h`.

## Risks
- This is a very large control surface; a caller can easily touch unrelated subsystems through a wrong constant.
- Indexed banks such as scratchpads, semaphores, pad configs, and reset selectors invite off-by-one mistakes.
- The header exposes both status and control addresses without guardrails, so accidental writes to status-like locations remain possible.
- Any divergence from the companion mask definitions would be difficult to detect at compile time.

## Test/Build Signals
- Build signal: successful inclusion verifies the macro namespace for a wide PSOC control surface.
- Static signal: the register map is regular and heavily indexed, consistent with auto-generated SoC register definitions.
- Runtime signal: validation requires hardware or simulation coverage across boot, reset, interrupt, communication, and pad/ADC subsystems.
- Because the file has no logic, build coverage alone says nothing about behavioral correctness.
