# Research: sources/linux/drivers/scsi/isci/probe_roms.h

## Purpose

`probe_roms.h` defines the ISCI OEM/user parameter ABI used by firmware, EFI variables, option ROM tables, and driver initialization. It also declares the retrieval functions implemented in `probe_roms.c`.

## Important APIs/Data Structures

- Speed constants define no speed and SAS/SATA generations 1 through 3, with generation 3 as maximum.
- `struct sci_user_parameters` contains module/user-tunable phy and timeout settings, including spin-up insertion, ALIGN insertion frequencies, per-phy max speed, concurrent spin-up, spin-up delay, inactivity/occupancy timeouts, and no-outbound-task timeout.
- `struct isci_oem_hdr` is the packed outer OEM header used by OROM/EFI data and includes signature, revision, length, checksum, and reserved fields.
- `enum sci_port_configuration_mode` defines manual and automatic port configuration modes.
- `struct sci_bios_oem_param_block_hdr` is the packed inner `ISCUOEMB` table header.
- `struct sci_oem_params` contains controller mode/spin-up/SSC/cable settings, per-port phy masks, and per-phy SAS address plus AFE TX amplitude controls.
- `struct isci_orom` packages one BIOS header and two controller parameter blocks.
- Declared APIs include `sci_oem_parameters_validate`, `isci_request_oprom`, `isci_request_firmware`, and `isci_get_efi_var`.

## Control Flow

- This header has no runtime control flow, but it defines the data flow for parameter discovery: retrieval functions return `struct isci_orom`, callers select a controller block, and validation applies the packed OEM fields.
- The `__KERNEL__` branch includes Linux firmware, PCI, EFI, and driver headers; the non-kernel branch supplies only the fixed dimensions needed by tooling that parses the table layout.
- Port configuration mode from `sci_oem_params.controller.mode_type` controls whether `port_config.c` initializes MPC or APC behavior.

## Dependencies

- Kernel builds require `<linux/firmware.h>`, `<linux/pci.h>`, `<linux/efi.h>`, and `isci.h`.
- The packed layout relies on fixed-width integer types and exact constants: `SCI_MAX_PORTS`, `SCI_MAX_PHYS`, and `SCI_MAX_CONTROLLERS`.
- EFI access depends on the vendor GUID and variable name constants defined here.

## Integration Points

- `probe_roms.c` uses the signatures, EFI identifiers, firmware name, OEM header, and `struct isci_orom` layout to retrieve parameter blobs.
- `port_config.c` uses the mode constants and OEM port phy masks after the selected `sci_oem_params` is stored in the host.
- `port.c` consults `sci_user_parameters` max-speed settings when validating whether a phy can join a port.
- The declared validation function is the boundary for checking detailed OEM field ranges before the rest of the driver trusts them.

## Risks

- The packed structs are firmware ABI. Field reordering, type-size changes, or padding changes would break table parsing.
- Bitfields inside `sci_oem_params.controller.do_enable_ssc` are compact and compiler-layout-sensitive; the packed table must match the expected target ABI.
- `SCI_MAX_*` dimensions are assumed throughout the listed files. Increasing them affects masks, arrays, and register layout assumptions.
- Manual mode semantics treat any nonzero port phy mask as sufficient to select MPC; ambiguous OEM data can therefore change topology behavior.
- Validation is declared but not implemented in this header, so users of the data must ensure validation has run before applying values.

## Test/Build Signals

- Build signals are ABI consistency and no unexpected padding warnings across kernel and non-kernel consumers.
- Data validation should cover all supported ROM versions, mode values, phy mask bounds, spin-up limits, and speed generation limits.
- Runtime signals come from `probe_roms.c` retrieval diagnostics and from downstream port-configuration success or failure.
- No standalone tests are defined in the header.
