# Research: sources/linux/drivers/bluetooth/hci_ag6xx.c

## Purpose
`hci_ag6xx.c` implements an HCI UART protocol driver for Intel AG6xx devices. Beyond standard H4 framing, its main job is manufacturing-mode firmware setup: optionally applying board data, streaming patch entries from Intel `.pbn` files into controller memory, and exiting manufacturing mode into operational firmware.

## Important APIs/data structures
- `struct ag6xx_data`: protocol-private runtime state with an RX reassembly skb and TX queue.
- `struct pbn_entry`: on-disk patch record used by Intel `.pbn` files, containing a destination address, patch length, and payload.
- `ag6xx_open()` / `ag6xx_close()` / `ag6xx_flush()`: initialize and destroy protocol state.
- `ag6xx_enqueue()` / `ag6xx_dequeue()`: maintain the UART TX queue and prepend the one-byte H4 packet type on dequeue.
- `ag6xx_recv()`: reconstructs H4 ACL/SCO/event packets with `h4_recv_buf()`.
- `intel_mem_write()`: splits a memory write into 247-byte chunks sent with vendor opcode `0xfc8e`.
- `ag6xx_setup()`: full Intel manufacturing-mode setup sequence, including version validation, optional bddata application, `.pbn` patch loading, manufacturing-mode exit, event-mask programming, and BDADDR checking.

## Control flow
1. The HCI UART layer registers this protocol via `ag6xx_init()`.
2. `ag6xx_open()` allocates per-protocol state and initializes the TX queue.
3. During controller setup, `ag6xx_setup()`:
   - assigns Intel helper callbacks (`set_diag`, `set_bdaddr`);
   - enters manufacturing mode with `btintel_enter_mfg()`;
   - reads and validates Intel version info, requiring hardware platform `0x37` and variant `0x0a`;
   - tries to load/apply `intel/ibt-hw-<platform>.<variant>.bddata`;
   - skips patching if `fw_patch_num` is already non-zero;
   - otherwise loads the matching `.pbn` file, iterates `struct pbn_entry` records until `addr == 0xffffffff`, and writes each patch into controller memory with `intel_mem_write()`;
   - exits manufacturing mode with reset, disables manufacturing event mask extensions, and checks the BDADDR.
4. Normal data path uses `ag6xx_enqueue()`/`ag6xx_dequeue()` and `ag6xx_recv()` for H4 traffic.

## Dependencies
- HCI UART infrastructure from `hci_uart.h`.
- Intel Bluetooth helper APIs from `btintel.h`.
- Linux firmware loader for bddata and `.pbn` patch files.
- Bluetooth sync command helpers for vendor opcode execution.

## Integration points
- Registers an `HCI_UART_AG6XX` protocol with manufacturer ID `2`.
- Reuses generic H4 frame parsing for runtime traffic, so the protocol-specific logic is concentrated in setup.
- Depends on Intel helper routines for manufacturing-mode transitions and BDADDR validation instead of open-coding the full sequence.

## Risks
- Setup is tied to very specific Intel hardware identifiers; unsupported platform/variant combinations fail fast.
- `.pbn` parsing trusts firmware layout enough to walk entries using embedded lengths, so corrupt patch files can abort setup mid-stream.
- Manufacturing mode is intrusive. Failures before `btintel_exit_mfg()` can leave the controller in a non-operational state until reinitialized.
- The bddata step is optional, but missing or incompatible board data may still lead to subtle runtime issues after a successful patch load.

## Test/build signals
- Build signal: `ag6xx_init()`/`ag6xx_deinit()` register and unregister the UART protocol.
- Runtime success signals: Intel version logging, optional bddata application, “Patching complete”, clean manufacturing-mode exit, and a successful BDADDR check.
- Runtime failure signals: unsupported platform/variant logs, missing firmware files, failed vendor memory writes, and frame reassembly errors in `ag6xx_recv()`.
