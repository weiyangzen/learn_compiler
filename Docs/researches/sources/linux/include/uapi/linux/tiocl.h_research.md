# Research: sources/linux/include/uapi/linux/tiocl.h

## Purpose
`tiocl.h` defines the TIOCLINUX console ioctl subcommands. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `tiocl_selection`; ioctl or command macros `_LINUX_TIOCL_H, TIOCL_SETSEL, TIOCL_SELCHAR, TIOCL_SELWORD, TIOCL_SELLINE, TIOCL_SELPOINTER, TIOCL_SELCLEAR, TIOCL_SELMOUSEREPORT, TIOCL_SELBUTTONMASK, TIOCL_PASTESEL, and 12 more`; and notable constants/attributes `TIOCL_SETSEL, TIOCL_SELCHAR, TIOCL_SELWORD, TIOCL_SELLINE, TIOCL_SELPOINTER, TIOCL_SELCLEAR, TIOCL_SELMOUSEREPORT, TIOCL_SELBUTTONMASK, TIOCL_PASTESEL, TIOCL_UNBLANKSCREEN, TIOCL_SELLOADLUT, TIOCL_GETSHIFTSTATE, TIOCL_GETMOUSEREPORTING, TIOCL_SETVESABLANK, and 7 more`.
The header exposes 22 preprocessor definitions, 1 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
user space passes TIOCL_* subcommand numbers and tiocl_selection data through the TIOCLINUX terminal ioctl to manipulate console selection, paste, blanking, keyboard state, and console metadata. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: none in this header; it relies on surrounding UAPI include context and literal constants.

## Integration points
consumed by virtual-console tooling and tty ioctl handlers; it has no include dependencies. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
operations are console-specific and historically security-sensitive; selection coordinates and subcommands must be validated against active console state. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/tiocl.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
