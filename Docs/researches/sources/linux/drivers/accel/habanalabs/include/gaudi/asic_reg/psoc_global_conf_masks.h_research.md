# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_global_conf_masks.h

## Purpose
This auto-generated header supplies bit shifts and masks for fields in the Gaudi `PSOC_GLOBAL_CONF` register block. It is the field-definition companion to the much larger `psoc_global_conf_regs.h` address map.

## Important APIs/Data Structures
The file exports `*_SHIFT` and `*_MASK` macros only. There are no functions or C data structures.

Notable field groups:
- Boot and PCIe control/status: `PCI_FW_FSM`, `BOOT_SEQ_*`, `SPI_MEM_EN`, `PRSTN`, `PCIE_EN`, `SPI_IMG_STS`, `PHY_STABLE`, `PRSTN_OVR`, `PCIE_PHY_RST_N`.
- Error and interrupt control: `RAZWI`, `ADC`, `BOOT_SEQ_TO`, `TIMEOUT_INTR`, `PERIPH_INTR`, `COMB_*`, and `AXI_ERR_INTR`.
- Shared communication/state: `SCRATCHPAD`, `SEMAPHORE`, `CPU_BOOT_STATUS`, `KMD_MSG_TO_CPU`, and `SPL_SOURCE`.
- Debug and protocol metadata: `I2C_MSTR1_DBG`, `TRACE_ADDR`, `ARUSER`, `AWUSER`, `TRACE_AWUSER`, `TRACE_ARUSER`, and `TARGETID`.
- Reset and repair controls: `MEM_REPAIR_*`, `WD_RST_CFG_*`, `MNL_RST_CFG_*`, `PRSTN_RST_CFG_*`, `SW_ALL_RST*`, `SOFT_RST*`, `UNIT_RST_N*`, `RST_SRC`, and `RST_CTRL`.
- Pad and ADC programming: `PAD_1V8_CFG`, `PAD_3V3_CFG`, `PAD_1V8_INPUT`, `BNK3V3_MS`, multiple `ADC_*` fields, `PAD_DEFAULT`, and `PAD_SEL`.

## Control Flow
There is no runtime control flow in the header. Its compile-time role is:
1. Let callers construct field values with shifts and masks.
2. Pair those field definitions with register addresses from `psoc_global_conf_regs.h`.
3. Support read-modify-write sequences against global configuration registers.

The operational sequencing itself lives in code elsewhere.

## Dependencies
- This header depends conceptually on the corresponding register-address header, even though it does not include it directly.
- It also depends on driver code following the usual mask/shift convention when composing field values.

No structs, helper macros, or external includes are defined here.

## Integration Points
Expected consumers are any PSOC-global configuration paths that need field-safe writes, especially:
- Boot sequencing and reset orchestration.
- Interrupt masking and status interpretation.
- Scratchpad/semaphore communication between firmware and host-side code.
- Padmux, ADC, and peripheral debug setup.

The link to `psoc_global_conf_regs.h` is the most direct integration point visible from this file set.

## Risks
- The file encodes low-level contracts; a wrong shift or mask corrupts every caller even if address definitions are correct.
- Some fields are single-bit enables while others are wide values; confusing them during read-modify-write can clobber adjacent configuration.
- Several macros use repeated generic field names like `VAL`, `IND`, or `MASK`, so pairing a field with the wrong register family is easy in handwritten code.
- The header provides no helper wrappers, so all type width and masking discipline must be enforced by callers.

## Test/Build Signals
- Build signal: compile success confirms the macros are available and syntactically valid.
- Static signal: the mask widths generally match the register roles implied by the names, especially for boot-state, interrupt, and pad-control fields.
- Runtime signal: correctness must be validated indirectly through the behavior of code that combines these masks with the companion address header.
- This file itself has no executable path to unit test.
