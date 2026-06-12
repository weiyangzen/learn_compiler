# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_hw.h

## Purpose

`qlcnic_hw.h` defines the shared hardware contract used by the qlcnic driver for 82xx and parts of common 83xx support. It names common BAR0 register indices, wraps register-table MMIO access, defines mailbox command IDs and event IDs, declares interrupt and MAC operation constants, sets ring-count limits, forward-declares core driver structures, and exposes 82xx hardware operation prototypes to the rest of the driver.

## Important APIs and Data Structures

- `enum qlcnic_regs` provides symbolic indices into `ahw->reg_tbl` for common device registers such as PEG halt status, firmware heartbeat, flash lock owner, driver active/state/scratch registers, firmware version registers, NPAR state, command/receive PEG state, ASIC temperature, firmware API, driver operation mode, and flash lock/unlock registers.
- `QLC_SHARED_REG_RD32()` and `QLC_SHARED_REG_WR32()` read/write common register-table entries from BAR0 through `adapter->ahw->pci_base0`.
- `QLCRDX()` and `QLCWRX()` read/write extended register-table entries from `ahw->ext_reg_tbl`.
- Mailbox command constants cover context creation/destruction, interrupt configuration, statistics, MTU, PHY access, PCI/NIC info, eSwitch, DCB, MAC stats, RSS, coalescing, LED, MAC/VLAN, link status, NIC function start/stop, IDC acknowledgement, and port configuration.
- Mailbox event constants include link events, broadcast events, completion/request events, time extension, DCBX changes, and SFP insert/remove events.
- `struct qlcnic_mailbox_metadata` records mailbox command metadata as command ID plus input/output argument counts.
- Ring limits include `QLCNIC_MAX_HW_TX_RINGS`, `QLCNIC_MAX_HW_VNIC_TX_RINGS`, `QLCNIC_MAX_TX_RINGS`, and `QLCNIC_MAX_SDS_RINGS`.
- The prototype block exposes 82xx operations for register access, LRO, promiscuous mode, NAPI, filters, coalescing, RSS, IP address notification, link events, diagnostics, loopback, CRB read/write, mailbox commands, context management, MAC/NIC/PCI info, board info, LED/beacon state, API locking, lifecycle, firmware polling, and firmware dump template helpers.

## Control Flow

This header does not implement control flow itself, but it shapes flow in the C files. The register enum and MMIO macros make common register access table-driven: users pass an adapter and symbolic enum, and the macro resolves the BAR0 offset through `ahw->reg_tbl`. The mailbox constants are consumed by command-building routines that allocate or fill `struct qlcnic_cmd_args` or `struct qlcnic_nic_req`, issue a firmware command, then interpret response arguments.

The function declarations also define the 82xx hardware interface boundary. `qlcnic_main.c` and hardware operation tables can call lifecycle and setup APIs without needing the low-level register/window details in `qlcnic_hw.c`. Datapath setup in `qlcnic_io.c` can add/delete NAPI contexts and issue receive-ring diagnostics through these declared entry points.

## Dependencies

The header depends on Linux MMIO accessors (`readl`, `writel`) and on types defined through included driver headers before use. It forward-declares qlcnic-specific structures so callers can include this header without pulling every concrete definition into the prototype section. Constants such as `BIT_0`, `BIT_1`, and `BIT_15` are expected from kernel bit definitions made available by surrounding includes.

## Integration Points

- `qlcnic_main.c` uses the register enum/macro layer for firmware IDC, heartbeat, driver-state, and device-state coordination, and uses the prototypes to set hardware operation tables.
- `qlcnic_hw.c` implements most of the 82xx function prototypes declared here.
- `qlcnic_init.c` uses register IDs and firmware/ROM helper prototypes to coordinate firmware load and validation.
- `qlcnic_io.c` uses NAPI, filtering, and diagnostic prototypes while handling datapath setup and receive status descriptors.
- Other qlcnic files not in this work item depend on the mailbox command IDs and prototypes to implement ethtool, sysfs, DCB, SR-IOV, and firmware dump behavior.

## Risks

- The `enum qlcnic_regs` order must match the register table installed in `qlcnic_main.c`; changing either side independently silently redirects MMIO to wrong offsets.
- MMIO macros evaluate their adapter/hardware expressions directly and assume valid `pci_base0`, `reg_tbl`, and `ext_reg_tbl` pointers.
- Mailbox command IDs are firmware ABI values; renumbering or reusing constants would break device communication.
- Ring-limit constants constrain queue setup and interrupt allocation; inconsistent changes can create out-of-bounds ring access or unsupported firmware requests.
- Forward declarations make compile dependencies lighter but can hide ABI drift until implementation files are compiled together.

## Test and Build Signals

- Build signals are strong: mismatched prototypes, missing forward declarations, or changed struct names should fail compilation in multiple qlcnic C files.
- Runtime signals include successful register-table initialization, firmware command issuance, interrupt setup, context creation, and NAPI add/remove paths.
- ABI-sensitive changes should be validated through probe on both 82xx and supported common/83xx paths because this header contains shared register and mailbox definitions.
- Static checks should focus on macro users to confirm symbolic register IDs remain within initialized table bounds.
