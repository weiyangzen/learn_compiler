# Research: sources/linux/drivers/soc/fsl/qe/tsa.c

## Purpose
This file implements a CPM1/QE Time Slot Assigner platform driver. It programs SI RAM routing tables and SI mode registers for TDM routes described in device tree, tracks per-serial timing and time-slot counts, and exports handles that other QE/CPM drivers use to connect serial engines to the TSA.

## Important APIs and Data Structures
The exported API is `tsa_serial_get_byphandle`, `tsa_serial_put`, `devm_tsa_serial_get_byphandle`, `tsa_serial_connect`, `tsa_serial_disconnect`, `tsa_serial_get_info`, and `tsa_serial_get_num`. `struct tsa` contains register mappings, SI RAM size, a lock for register updates, version, enabled TDM bitmap, TDM clock state, and six serial entries. `struct tsa_tdm` stores the clock handles and assembled SIMODE bits. `struct tsa_entries_area` tracks the active SI RAM slice while route entries are emitted.

## Control Flow
`tsa_probe` allocates the controller, determines CPM1 or QE from OF match data, maps `si_regs` and `si_ram`, initializes all SI RAM entries as terminal entries, parses child TDM nodes, and writes final CPM1 or QE SI mode and enable registers. Parsing first validates the set of TDM ids, then for each child builds mode flags, enables required clocks, writes RX and TX route entries from `fsl,rx-ts-routes` and `fsl,tx-ts-routes`, and accumulates serial info. Connect/disconnect paths either update CPM1 SICR SCC mux bits or call `ucc_set_qe_mux_tsa` for QE.

## Dependencies
The driver uses OF/platform APIs, clock APIs, big-endian I/O accessors, CPM/QE dt-bindings for serial ids, and UCC mux helpers from `soc/fsl/qe/ucc.h`. QE support is conditional on `CONFIG_QUICC_ENGINE`; CPM1 support is conditional on `CONFIG_CPM1`.

## Integration Points
QMC and other serial users obtain `struct tsa_serial` by phandle with one argument naming the serial id. Device tree child TDM nodes provide `reg`, clock names, route arrays, and mode booleans such as common RX/TX pins, clock edge, fsync polarity, and double-speed clock. The exported serial info provides frame sync rate, bit rate, and time-slot counts used by consumers when programming QMC tables.

## Risks
Route arrays must be even-length count/serial-id pairs and fit into the allocated SI RAM slice. CPM1 and QE use different entry widths and bit layouts, so version selection errors corrupt routing. Error cleanup in clock parsing must disable and put only initialized clocks; the remove path mirrors this and is sensitive to field mixups. Concurrent serial connect/disconnect relies on the controller spinlock.

## Test and Build Signals
Build with both CPM1 and QE enabled to exercise both match data paths and entry formats. Runtime checks include successful clock acquisition, valid serial info returned to clients, correct refusal of invalid TDM or serial ids, and observable SI RAM programming from expected route arrays. Probe failure on undersized SI RAM routes is an important negative signal.
