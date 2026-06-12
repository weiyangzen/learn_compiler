# Research: sources/linux/drivers/tty/ipwireless/main.h

## Purpose

`main.h` provides the shared top-level declarations for the IPWireless PCMCIA driver. It defines the driver identity strings, shared queue sizes, forward declarations, the per-device state object, and module parameter externs consumed by the IPWireless submodules.

## Important APIs/Data Structures

- `IPWIRELESS_PCCARD_NAME`, `IPWIRELESS_PCMCIA_VERSION`, and `IPWIRELESS_PCMCIA_AUTHOR` feed module metadata and log messages.
- `IPWIRELESS_TX_QUEUE_SIZE` and `IPWIRELESS_RX_QUEUE_SIZE` define large per-driver queue limits used by tty/network paths.
- `struct ipw_dev` is the root per-card state:
  - `link` points to the PCMCIA core device.
  - `is_v2_card` records detected card revision behavior.
  - `attr_memory` and `common_memory` hold mapped PCMCIA memory windows.
  - `hardware`, `network`, and `tty` are the three internal layer contexts.
  - `work_reboot` defers card reset work.
- `ipwireless_debug`, `ipwireless_loopback`, and `ipwireless_out_queue` are declared as shared module parameters.

## Control Flow

This header has no executable control flow. It enables `main.c` to allocate and populate `struct ipw_dev`, while `network.c` and `tty.c` consume the exported module parameter state and constants during their own runtime paths.

## Dependencies

- Kernel scheduler and type definitions for `struct work_struct` and fixed-width types.
- PCMCIA headers for `struct pcmcia_device` and CIS declarations.
- `hardware.h` for `struct ipw_hardware` forward compatibility and related channel/control constants used by the broader IPWireless subsystem.

## Integration Points

- Included by `main.c`, `network.c`, and `tty.c`.
- `struct ipw_dev` is the object stored in `pcmcia_device->priv` and passed through PCMCIA attach/remove paths.
- Queue-size and debug parameter declarations form shared configuration between the PCMCIA module, PPP transmit path, and tty write path.

## Risks

- The queue-size macros are global constants with memory/latency implications for tty transmit accounting.
- `IPWIRELESS_STATE_DEBUG` is defined unconditionally here; any conditional debug code in adjacent files will see it enabled.
- Header spelling and comments are old-driver style, but ABI-relevant constants and structure layout should not be casually changed because the C files use this as their shared internal contract.

## Test/Build Signals

- Successful compilation of all IPWireless C files is the primary signal because this header binds their shared types.
- Module metadata in `main.c` should reflect the name, version, and author macros from this header.
