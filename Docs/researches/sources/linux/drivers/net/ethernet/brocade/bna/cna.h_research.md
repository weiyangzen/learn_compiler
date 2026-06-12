# Research: sources/linux/drivers/net/ethernet/brocade/bna/cna.h

## Purpose
`cna.h` is a small common header for the QLogic/Brocade CNA driver files. It centralizes Linux kernel includes, a state-machine fault reporting macro, firmware file names, and one shared symbolic-name limit.

## Important APIs/Data Structures
- `bfa_sm_fault(__event)` logs state-machine assertion failures with file, line, and event.
- `extern char bfa_version[]` declares a shared version string defined outside this file.
- `CNA_FW_FILE_CT` and `CNA_FW_FILE_CT2` name the firmware blobs used for CT and CT2 devices.
- `FC_SYMNAME_MAX` defines a 256-byte symbolic-name maximum.

## Control Flow
- The header has no runtime control flow. Its macro is invoked by BNA state-machine default cases to report unexpected events without directly crashing in this header.

## Dependencies
- Includes Linux kernel, types, mutex, PCI, delay, bitops, timer, interrupt, VLAN, and Ethernet headers.
- Consumed by `bna_types.h`, `bnad.c`, `bnad_ethtool.c`, and `cna_fwimg.c` in this subset.

## Integration Points
- Firmware file-name macros are used by `cna_fwimg.c` for `request_firmware` and by `bnad.c` module metadata through `MODULE_FIRMWARE`.
- `bfa_sm_fault` is used by state-machine implementation code to report invalid events.
- The included Linux headers provide common base types for the rest of the BNA headers.

## Risks
- Firmware file-name changes must match installed firmware in `/lib/firmware` and module metadata, or probe will fail to load firmware.
- `bfa_sm_fault` only logs; callers must still handle invalid state appropriately because this macro does not stop execution.
- Broad includes can mask missing direct includes in consumers.

## Test/Build Signals
- Build should confirm all users still see required kernel types and firmware macros.
- Runtime probe should verify CT and CT2 firmware names resolve successfully and module firmware aliases are correct.
