# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_global_conf_regs.h

## Purpose
This header is the address map for the Gaudi2 `PSOC_GLOBAL_CONF` register bank. It exposes a very broad platform-control surface: boot/reset state, scratchpads, semaphores, interrupt aggregation, SPI and memory-copy helpers, AXI split/drain controls, pad configuration, scrambler tables, ADC programming, and assorted debug or board-management registers.

## Important APIs/data structures
- The main API is the `mmPSOC_GLOBAL_CONF_*` macro family.
- The map begins with boot/reset/control registers such as `PCI_FW_FSM`, `BOOT_SEQ_RE_START`, `BTM_FSM`, `BOOT_SEQ_TIMEOUT`, `QSPI_SPI`, `PRSTN`, `PCIE_EN`, `SPI_IMG_STS`, and `BOOT_SEQ_FSM`.
- Shared software coordination storage is explicit:
  - `NON_RST_FLOPS_*` and `COLD_RST_FLOPS_*`
  - `SCRATCHPAD_0..31`
  - `SEMAPHORE_0..31`
- Interrupt/status families include timeout/peripheral/combined interrupts, ARC watchdog interrupt state, SMB alert state, AXI error/RAZWI state, ECO interrupts, and various boot or DMA error registers.
- Functional helper engines include SPI DMA/direct-write groups, BSAC access, memory repair, memory-copy control/status/address registers, AXI split policy registers, AXI drain configuration, and terminate-read windows.
- Large configuration banks cover `PAD_1V8_CFG_*`, `PAD_SEL_*`, `SCRAM_POLY_H3_*`, `ADC_*`, and auxiliary control registers near the end of the file.

## Control flow
- The register layout suggests several phased flows rather than one monolithic sequence.
- Boot-time flow likely uses the early `BOOT_*`, `PRSTN`, `PCIE_*`, `SPI_*`, and `BTL_*` registers to select boot source, manage reset propagation, and observe bring-up state.
- Runtime coordination flow uses scratchpads, semaphores, CPU/KMD status, interrupt cause/mask registers, and peripheral control/status registers.
- Maintenance/service flow programs SPI DMA, memory-copy operations, AXI split/drain behavior, scrambler or pad state, and ADC monitoring.
- The later banks are mostly table-driven configuration spaces, implying indexed loops in higher-level code rather than single-register point operations.

## Dependencies
- This file is designed to be consumed with `psoc_global_conf_masks.h`.
- It depends on substantial surrounding platform code: boot orchestration, interrupt handling, peripheral initialization, memory-policy setup, and board-management logic.
- The breadth of named blocks implies cross-subsystem dependency on PCIe, SPI/QSPI, I2C/SMBus, trace, watchdogs, ADC hardware, and AXI/fabric policy code.

## Integration points
- This is one of the strongest integration hubs in the listed sources: it touches firmware boot, host coordination, peripheral policy, memory movement, and fabric control.
- Scratchpad and semaphore banks are direct integration points between software agents.
- AXI split/override/drain and scrambler registers integrate the PSOC configuration bank with broader system interconnect and memory behavior.
- Pad, ADC, and alert controls show board-level and hardware-monitoring integration, not just OS-level device control.

## Risks
- The namespace is huge and heterogeneous, which raises the chance of using the wrong macro family in generic helper code.
- Repetitive tables such as `PAD_1V8_CFG_*`, `PAD_SEL_*`, `SCRAM_POLY_H3_*`, and `ADC_*` are especially prone to indexing bugs.
- The bank contains both operationally critical boot/reset controls and less critical monitoring knobs; mistakes can escalate from local faults to whole-platform instability.
- Some naming irregularities and very large repeated ranges increase review burden, especially when code computes register addresses or iterates through banks.

## Test/build signals
- The file is compile-safe and internally organized into recognizable register families despite its size.
- Dense, contiguous ranges for scratchpads, semaphores, pads, scrambler coefficients, and ADC control are useful structural validation signals.
- There are no embedded tests. Meaningful validation would require boot and reset-path tests, scratchpad/semaphore exchange tests, interrupt routing checks, SPI DMA and memory-copy execution, AXI policy verification, and board-level pad/ADC behavior checks.
- The auto-generated banner indicates that the register database, not manual editing, is the expected source of truth.
