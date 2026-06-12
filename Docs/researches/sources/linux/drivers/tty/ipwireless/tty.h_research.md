# Research: sources/linux/drivers/tty/ipwireless/tty.h

## Purpose

`tty.h` declares the tty-layer interface for the IPWireless driver. It hides `struct ipw_tty` internals while exposing lifecycle, receive, modem-type, and control-line notification hooks to the PCMCIA and network layers.

## Important APIs/Data Structures

- Opaque `struct ipw_tty` represents a registered IPWireless tty endpoint.
- Forward declarations for `struct ipw_hardware` and `struct ipw_network` keep the header decoupled.
- Lifecycle APIs:
  - `ipwireless_tty_init()` and `ipwireless_tty_release()` manage the global tty driver.
  - `ipwireless_tty_create()` and `ipwireless_tty_free()` manage per-card tty endpoints.
- Data/control APIs:
  - `ipwireless_tty_received()` pushes received bytes into a tty endpoint.
  - `ipwireless_tty_is_modem()` identifies modem ttys for PPP routing.
  - `ipwireless_tty_notify_control_line_change()` applies hardware modem-line changes to a tty.

## Control Flow

The expected sequence is global tty initialization during module load, per-device tty creation after hardware and network setup, data/control callbacks while the card is active, per-device tty free before network free, and global tty release during module unload.

## Dependencies

- Uses Linux type definitions for integer widths.
- Depends on opaque IPWireless hardware and network objects supplied by adjacent driver layers.

## Integration Points

- `main.c` drives global and per-card tty lifetime.
- `network.c` delivers incoming data and control-line changes through this header.
- `tty.c` implements the declarations and calls back into network/hardware through their own headers.

## Risks

- The comment in `tty.c` requires `ipwireless_tty_free()` before `ipwireless_network_free()`; this ordering is not enforceable from the header.
- Consumers must hold valid `struct ipw_tty *` objects and avoid callbacks after detach has started.
- Control-line semantics depend on shared constants from `hardware.h`, not this header.

## Test/Build Signals

- Compile coverage of `main.c`, `network.c`, and `tty.c` confirms the header contract.
- Runtime validation should show tty creation/free around PCMCIA attach/detach and correct data/control delivery from the network layer.
