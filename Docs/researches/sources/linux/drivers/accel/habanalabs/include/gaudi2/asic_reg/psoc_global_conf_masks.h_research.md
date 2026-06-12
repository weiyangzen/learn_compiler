# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_global_conf_masks.h

## Purpose
This header defines the field encodings for the large Gaudi2 `PSOC_GLOBAL_CONF` register bank. It is the bitfield vocabulary for boot and reset sequencing, scratchpads and semaphores, interrupt aggregation, SPI/QSPI and DMA helpers, memory-copy engine control, AXI split/override policy, pad configuration, scrambler settings, ADC/monitoring controls, and several miscellaneous platform-management features.

## Important APIs/data structures
- The API is the `PSOC_GLOBAL_CONF_<REGISTER>_<FIELD>_{SHIFT,MASK}` macro set.
- Boot/reset fields are extensive: restart causes, boot FSM states, ROM delay, software boot controls, PCIe and PRST management, boot image status, timeout masking, and reset delay programming.
- Coordination/state-sharing fields include 32 scratchpads and 32 semaphores, each exposed as full-width registers.
- Interrupt and peripheral control fields cover timeout interrupts, combined peripheral interrupts, ARC watchdog state, SMB alert handling, PCIe-to-PSOC error signaling, and multiple low-level peripheral status bits.
- Data-movement/policy fields include SPI DMA controls, direct SPI access helpers, scratchpad initialization, memory-copy source/destination/current addresses, AXI protection/AXUSER overrides, AXI split policy, AXI drain policy, and terminate-read windows.
- Platform tuning fields extend into pad voltage/select programming, scrambler enable/polynomial tables, ADC configuration and auxiliary STM control, and DFT/debug control.

## Control flow
- The file contains no code, but the field groupings show several distinct control flows.
- Early-boot flow: choose boot media/policy, manage PRST/PCIe gating, observe boot FSM state, and interpret restart causes.
- Runtime coordination flow: use scratchpads/semaphores for software or firmware communication, observe boot/CPU/KMD status, and mask/unmask interrupts.
- Service/maintenance flow: configure SPI DMA or memory-copy engines, adjust AXI split and drain behavior, program terminate-read windows, and inspect error/alert causes.
- Platform-tuning flow: program pad, scrambler, and ADC-related fields, likely during board initialization or factory calibration rather than hot paths.

## Dependencies
- The masks pair directly with `psoc_global_conf_regs.h`.
- Correct usage depends on higher-level firmware or driver orchestration because many fields interact: boot FSM control, reset cause latching, interrupt aggregation, memory-copy sequencing, and AXI policy overrides.
- The variety of features implies dependency on many external subsystems: PCIe, SPI/QSPI, I2C/SMBus, trace, ADC, ARC watchdogs, and memory-access infrastructure.

## Integration points
- This is a central SoC-management interface rather than a narrow functional block.
- It integrates with boot firmware handoff, host-driver/embedded-CPU messaging, board-management and peripheral enablement, and memory-access control.
- Scratchpads and semaphores are explicit integration points for software coordination.
- AXI split, AXUSER override, scrambler, and drain fields tie the block into fabric policy and memory-system safety/performance management.

## Risks
- The header is extremely broad; one mistaken register/field selection can affect unrelated platform functions.
- Many fields are latched status or interrupt causes next to writable control bits, increasing read/modify/write hazards.
- Boot/reset and PRST/PCIe controls are high risk because a wrong value can destabilize the platform rather than just a single device path.
- Repetitive banks such as scratchpads, semaphores, pad configs, scrambler coefficients, and ADC channels create indexing and copy/paste risks.
- Since the file only supplies masks, type/width errors will not be caught by the compiler.

## Test/build signals
- The file is structurally regular and auto-generated, with consistent `SHIFT`/`MASK` pairs across a very large address space.
- It is compile-safe but functionally high-stakes.
- Validation would need multiple layers: boot/reboot cause tests, scratchpad/semaphore access, interrupt routing, SPI DMA and memory-copy engine tests, AXI split/drain behavior, peripheral alert flows, and board-level pad/ADC/scrambler verification.
- The presence of many complete feature families is a strong signal that this header is a primary platform-control contract for the PSOC side of Gaudi2.
