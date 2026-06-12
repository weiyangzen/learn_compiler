# Research: sources/linux/net/wireless/wext-priv.c

## Purpose

`wext-priv.c` implements the private Wireless Extensions ioctl wrapper. It exposes driver private ioctl descriptions to user space and handles the awkward legacy `struct iw_priv_args` calling convention for private SET and GET operations.

## Important APIs/Data Structures

- `iw_handler_get_private()` returns the driver's private ioctl descriptor table.
- `iw_priv_type_size[]`, `get_priv_size()`, and `adjust_priv_size()` compute byte counts from `IW_PRIV_TYPE_*` and `IW_PRIV_SIZE_*` fields.
- `ioctl_private_call()` invokes native private handlers.
- `compat_private_call()` translates compat `iw_point` payloads before invoking the same core helper.

## Control Flow

For `SIOCGIWPRIV`, the caller receives the descriptor list or `-E2BIG` with the required length. For other private commands, `get_priv_descr_and_size()` locates the descriptor, computes whether payload data fits inside the `iwreq` union or requires a user pointer, and accounts for sub-ioctl handlers. Pointer-backed commands are copied into a temporary buffer for SET, passed to the driver handler, and copied back for GET. `-EIWCOMMIT` is converted through `call_commit_handler()`.

## Dependencies

This file relies on `dev->wireless_handlers->private`, `private_args`, and `num_private_args` from `net/iw_handler.h`, uaccess helpers, `struct iwreq`/`struct iw_point`, and `call_commit_handler()` from the WEXT core.

## Integration Points

`wext-core.c` dispatches private commands here after handler lookup. Legacy wireless drivers define private handler arrays and descriptor metadata; user-space tools query those descriptors and then issue driver-specific commands.

## Risks

Private ioctl metadata is driver supplied and historically loose. Wrong descriptor sizes can cause truncation, unexpected inline-versus-pointer handling, or over-copying. The wrapper intentionally forbids mixed SET/GET private commands through `iw_handler`, which can surprise old driver designs. Compat mode must preserve the 32-bit pointer and length fields exactly.

## Test/Build Signals

The file is relevant when `CONFIG_WEXT_PRIV` is enabled and, for compat paths, `CONFIG_COMPAT`. Useful tests are `SIOCGIWPRIV` sizing behavior, private SET/GET commands with fixed and variable lengths, sub-ioctl descriptors with empty names, and drivers returning `-EIWCOMMIT`.
