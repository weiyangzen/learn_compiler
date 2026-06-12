# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/aldebaran_ppsmc.h

## Purpose

`aldebaran_ppsmc.h` defines the Aldebaran PMFW/SMC message ABI used by the driver to address SMU commands and interpret basic SMU response codes. It is a compact firmware contract header, not executable logic.

## Important APIs and Data Structures

- Response code macros define success and common failure states: `PPSMC_Result_OK`, `PPSMC_Result_Failed`, `PPSMC_Result_UnknownCmd`, `PPSMC_Result_CmdRejectedPrereq`, and `PPSMC_Result_CmdRejectedBusy`.
- `PPSMC_MSG_*` macros assign numeric message IDs for version queries, resets, feature control, DRAM table locations, table transfers, DPM min/max controls, workload masks, voltage/power limit queries, memory channel and bad HBM page notifications, GMI/XGMI-related controls, GFXOFF controls, determinism controls, STB-to-DRAM logging, board power calibration, heavy SBR, and RMA/bad-page flag handling.
- Reset type macros define arguments for warm reset, driver mode 1 reset, driver mode 2 reset, PCIe link reset, BIF link reset, and PF0 FLR reset.
- `GFXOFF_ERROR_e` defines firmware-side GFXOFF error/status categories.
- `PPSMC_Result` and `PPSMC_Msg` are `uint32_t` typedefs.

## Control Flow

There is no runtime control flow in this header. The control relationship is declarative: backend code maps common SMU messages to these Aldebaran-specific numeric IDs, sends those IDs through the SMU mailbox, and compares firmware response register values against the result macros.

Message numbering also documents capability order. For example, driver setup typically uses version, DRAM address, table transfer, feature, and DPM messages, while reset and diagnostic paths use the reset, STB, HBM, and SBR-oriented IDs.

## Dependencies

The file depends only on fixed-width integer types already available in the kernel include context. It uses `#pragma pack(push, 1)` around the typedef and enum declarations, though the file primarily defines scalar IDs.

## Integration Points

Aldebaran backend code uses these constants to populate common-to-ASIC message maps and to send mailbox commands through the generic SMU message layer. `amdgpu_smu.c` selects the Aldebaran backend for MP1 IP version `13.0.2`, and that backend is responsible for translating common operations such as reset, feature control, DPM settings, power limits, table transfers, STB collection, and HBM bad-page updates into these message IDs.

## Risks

The numeric IDs are firmware ABI values; renumbering or reusing them incorrectly will send the wrong PMFW command. Some messages are marked retired in comments, so backend logic must avoid assuming old reset behavior across firmware versions. `PPSMC_Message_Count` must remain consistent with the highest supported message ID range expected by mapping tables.

## Test and Build Signals

Build validation is mostly compile-time: Aldebaran backend message maps must resolve all referenced `PPSMC_MSG_*` constants. Runtime signals include successful SMU version/driver interface version queries, table transfers, feature enablement, reset commands, STB dump commands, and absence of unknown-command or rejected-prerequisite responses from firmware.
