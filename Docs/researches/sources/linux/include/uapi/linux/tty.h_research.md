# Research: sources/linux/include/uapi/linux/tty.h

## Purpose
This header exports public TTY line discipline numbers used by userspace to select protocol handling for terminal devices.

## Important APIs/Data Structures
The ABI consists of `N_*` constants such as `N_TTY`, `N_PPP`, `N_HCI`, `N_GSM0710`, `N_MCTP`, and `N_CAN327`. `NR_LDISCS` is defined as the newest line discipline number plus one.

## Control Flow
Userspace or kernel components refer to these numbers when querying or setting a TTY line discipline. Once selected, the TTY core dispatches read/write and receive processing to the corresponding discipline implementation.

## Dependencies
The file is self-contained and does not include other headers.

## Integration Points
It integrates serial devices with higher-level protocols such as PPP, Bluetooth HCI UART, CAN adapters, MCTP over serial, and GSM multiplexing.

## Risks
Line discipline IDs are stable ABI values. Reusing or renumbering them would break tools and daemons that configure serial links.

## Test/Build Signals
Build signals are simple inclusion and macro use. Runtime signals include successful `TIOCSETD`/`TIOCGETD` operations for supported line disciplines and expected kernel errors for unavailable ones.
