# Research: sources/linux/drivers/scsi/device_handler/scsi_dh_emc.c

## Purpose
`scsi_dh_emc.c` implements the EMC CLARiiON AX/CX/FC SCSI device handler. It supports active/passive path management by reading EMC VPD page 0xC0, determining storage processor ownership, blocking I/O on non-owned paths, and sending CLARiiON trespass MODE SELECT commands to move ownership.

## Important APIs/Data Structures
- `struct clariion_dh_data` stores handler flags, a shared command buffer, LUN state, port number, default SP, and current SP.
- `long_trespass` and `short_trespass` are static MODE SELECT page 0x22 payloads used for different CLARiiON families.
- Handler flags include `CLARIION_SHORT_TRESPASS` and `CLARIION_HONOR_RESERVATIONS`.
- LUN states are `CLARIION_LUN_UNINITIALIZED`, `UNBOUND`, `BOUND`, and `OWNED`.
- `clariion_dh` registers `attach`, `detach`, `check_sense`, `activate`, `prep_fn`, and `set_params`.

## Control Flow
Attach allocates `clariion_dh_data`, parses standard inquiry data to determine whether short trespass is required, fetches VPD page 0xC0, parses current/default SP and LUN state, updates `sdev->access_state`, and stores the handler data.

Activation calls `clariion_send_inquiry()` first. If the path already owns the LUN, it completes. Otherwise it calls `send_trespass_cmd()`, which selects the long or short page 0x22 payload, applies the honor-reservations bit semantics, builds a MODE SELECT or MODE SELECT(10) CDB, and executes it. After trespass, it re-reads page 0xC0 to refresh ownership. `clariion_prep_fn()` rejects I/O unless the path state is owned. `clariion_check_sense()` handles passive path, array copy, and unit-attention cases for retry/error behavior.

## Dependencies
The file depends on SCSI device-handler APIs, SCSI command execution, VPD page retrieval through `scsi_get_vpd_page()`, sense validation, block request flags, and kernel allocation/module support. It uses EMC-specific VPD page layouts and MODE SELECT page 0x22 conventions.

## Integration Points
- Registers as handler name `"emc"` for multipath configurations.
- DM multipath may pass two parameters through `clariion_set_params()`: short trespass and honor reservations.
- Updates `sdev->access_state` to express optimal/standby and preferred information based on SP ownership.
- Intercepts request preparation and sense handling to steer traffic away from passive paths.

## Risks
- The VPD page 0xC0 parser uses fixed byte offsets; firmware format changes or malformed data can misclassify paths.
- The static trespass payloads are modified before copying, so flag handling must avoid unintended persistent bit changes across activations.
- Sending trespass during array copy or firmware upgrade can be disruptive; the sense handler tries to detect those cases but depends on exact sense codes.
- `prep_fn` hard-fails non-owned paths; stale ownership information may cause avoidable I/O errors until refreshed.

## Test/Build Signals
- Build requires `CONFIG_SCSI_DH_EMC`.
- Attach logs should identify CLARiiON model, SP, port, LUN state, and default SP.
- Functional tests should cover long and short trespass, honor-reservation parameter changes, owned versus passive path prep, NDU/array-copy sense handling, and VPD page parse failure.
