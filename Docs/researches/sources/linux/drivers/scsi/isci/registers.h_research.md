# Research: sources/linux/drivers/scsi/isci/registers.h

## Purpose

`registers.h` is the SCU hardware register contract for the ISCI driver. It defines bit masks, shifts, register offsets, and packed memory-mapped register structures for VIIT/IIT entries, SMU, SDMA, transport/link layer, SGPIO, port task scheduler, AFE, protocol engine groups, and the top-level SCU BAR layout.

## Important APIs/Data Structures

- Bitfield helper macros such as `SCU_GEN_VALUE`, `SCU_GEN_BIT`, `SCU_SET_BIT`, and register-specific helpers produce shifted/masked values for MMIO programming.
- `struct scu_viit_entry` and `struct scu_iit_entry` describe initiator/virtual initiator table entries used for SAS address and logical port validity.
- SMU definitions include post context port fields, interrupt status/mask bits, queue controls, task table base registers, completion queues, and remote node context base registers.
- Link-layer and transport-layer definitions include SAS/SATA timeout, link-rate, frame counter, hang-detection, and protocol-control registers.
- `struct scu_port_task_scheduler_registers` and `struct scu_port_task_scheduler_group_registers` define per-port scheduler control/status pairs and protocol-engine mapping registers.
- `struct scu_afe_transceiver` and `struct scu_afe_registers` define analog front-end controls, status, SSC, and per-transceiver TX/RX tuning registers.
- `struct scu_peg_registers` and `struct scu_registers` compose the larger protocol-engine and BAR1 memory map.

## Control Flow

- This header has no executable control flow. Its control role is declarative: other files perform `readl`/`writel` operations against the layouts and bit macros defined here.
- Register update order is enforced by callers. For example, `port.c` writes VIIT SAS address fields and then writes the VIIT status word last, using constants from this header.
- Port scheduler state is controlled by callers setting or clearing `SCU_PTSxCR_GEN_BIT(ENABLE)` and `SCU_PTSxCR_GEN_BIT(SUSPEND)` against the structures declared here.

## Dependencies

- The file depends on Linux integer types such as `u32`.
- It is consumed by ISCI runtime files that hold `__iomem` pointers to these structures, especially `port.h` and `port.c` in this subset.
- It assumes SCU hardware register layout and BAR offsets are stable and match the silicon documentation.

## Integration Points

- `port.h` stores pointers to `struct scu_port_task_scheduler_registers` and `struct scu_viit_entry` in `struct isci_port`.
- `port.c` uses VIIT constants and scheduler control bits to mark ports valid, suspend/resume schedulers, and post dummy resources.
- `probe_roms.h` OEM AFE settings correspond conceptually to the AFE register fields declared here, although application of those fields occurs outside this listed subset.
- Remote-device and port code rely on context-command values defined elsewhere, but the register post and queue destinations are part of the SMU layout in this header.

## Risks

- Any wrong offset, reserved-space size, or structure member order can redirect MMIO reads/writes to the wrong hardware register.
- Macros rely on correct mask/shift pairing; using a raw value outside the field width can silently truncate or corrupt adjacent fields.
- The top-level structures model hardware address space, not normal memory. They must be used only through MMIO accessors and correct `__iomem` pointers.
- Reserved fields preserve layout alignment. Removing or resizing them is hazardous even if no C code references them directly.
- Hardware-specific constants make this header unsuitable for generalized SAS hardware without careful audit.

## Test/Build Signals

- Build signals include successful compilation of users that take addresses of nested register members and use the bit macros.
- Runtime signals include correct port scheduler enable/suspend behavior, valid VIIT programming, working completion queues, and absence of MMIO-related hardware faults.
- Validation should include register offset audits against hardware documentation and smoke tests that exercise port start, link-up, I/O posting, and scheduler suspension.
- No standalone tests are present; the primary evidence is kernel build plus hardware bring-up behavior.
