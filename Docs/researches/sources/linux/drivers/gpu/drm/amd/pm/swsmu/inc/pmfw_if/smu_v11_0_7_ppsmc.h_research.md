# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_0_7_ppsmc.h

## Purpose
- Defines PPSMC mailbox result codes and message IDs for SMU 11.0.7 firmware.
- Provides the numeric command namespace used by the driver for feature control, table transfers, BACO/D3, DPM limits, GFXOFF, media block power, logging, reset, thermal, memory, GPO, and USB-related operations.

## Important APIs/Data Structures
- `PPSMC_Result_*` constants define standard firmware response values: OK, failed, unknown command, prerequisite rejection, and busy rejection.
- `PPSMC_MSG_*` macros are the command IDs; examples include feature masks, `SetDriverDramAddr*`, `TransferTable*`, `EnterBaco`, `SetSoftMinByFreq`, `AllowGfxOff`, `PowerUpVcn`, `Mode1Reset`, `SetPptLimit`, `SetFwDstatesMask`, `SetThrottlerMask`, and `DriverMode2Reset`.
- `PPSMC_VERSION` and `PPSMC_Message_Count` mark interface version and command namespace size.

## Control Flow
- The driver writes an argument, sends one `PPSMC_MSG_*` ID through the SMU mailbox, and checks the returned `PPSMC_Result_*`.
- Table transfers require programming high/low DRAM address messages before issuing `TransferTableSmu2Dram` or `TransferTableDram2Smu`.
- Power and reset flows compose multiple messages, for example preparing MP1 for unload before reset or using BACO/D3 messages around suspend paths.

## Dependencies
- Depends on the platform mailbox implementation knowing these exact numeric IDs.
- Depends on companion driver-interface table headers for the payload selected by table-transfer messages.
- Uses only preprocessor constants, with no direct include dependencies beyond fixed-width types not needed in this file.

## Integration Points
- Consumed by SMU 11.0.7 AMDGPU power-management code when dispatching commands to firmware.
- Integrates with display/media paths through GFXOFF, VCN/JPEG power, video FPS, and DC-mode DPM queries.
- Integrates with RAS/platform handling through retired HBM pages, SMBUS interrupt, GPO masks, and reset messages.

## Risks
- Message IDs contain gaps and late high values such as `DisallowGpo`, `Enable2ndUSB20Port`, and `DriverMode2Reset`; range checks must not assume a dense enum.
- `GetRunningSmuFeatures*` naming differs from some older headers that use enabled-feature terminology.
- Wrong address setup before table transfer can make PMFW read or write the wrong memory.

## Test/Build Signals
- Build signal is successful inclusion by SMU 11.0.7 code.
- Runtime signals include successful `TestMessage`, version query, feature-mask reads, table transfers, and expected response-code handling for busy or prerequisite failures.
- Suspend, BACO, GFXOFF, VCN/JPEG, and reset tests provide coverage for the riskiest commands.
