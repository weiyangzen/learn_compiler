# Research: sources/linux/net/tls/Kconfig

## Purpose

`Kconfig` defines configuration options for the kernel TLS subsystem, hardware TLS offload, and legacy TCP stack bypass offload.

## Important APIs/Data Structures

- `config TLS` is a tristate option depending on `INET`. It selects `CRYPTO`, `CRYPTO_AES`, `CRYPTO_GCM`, and `NET_SOCK_MSG`.
- `config TLS_DEVICE` is a boolean option depending on `TLS`. It selects `SKB_DECRYPTED`, `SOCK_VALIDATE_XMIT`, and `SOCK_RX_QUEUE_MAPPING`.
- `config TLS_TOE` is a boolean option depending on `TLS` for legacy hardware TCP stack bypass support.

## Control Flow

Kconfig evaluation first enables the base TLS module or built-in support through `TLS`. If selected, hardware offload can be enabled through `TLS_DEVICE`, which turns on socket transmit validation and decrypted-SKB infrastructure. `TLS_TOE` separately enables legacy bypass support.

## Dependencies

The file depends on the networking Kconfig environment and the `INET` TCP/IP stack. It selects crypto and socket helper features needed by files compiled from the TLS Makefile.

## Integration Points

- `Makefile` uses `CONFIG_TLS`, `CONFIG_TLS_DEVICE`, and `CONFIG_TLS_TOE` to choose objects.
- `tls.h` uses `CONFIG_TLS_DEVICE` to expose real device-offload declarations or inline `-EOPNOTSUPP` stubs.
- Device offload files compile only when `TLS_DEVICE` is enabled.

## Risks

- Selecting TLS without required crypto primitives would break runtime record encryption/decryption; this file mitigates that by selecting AES/GCM and CRYPTO.
- Hardware offload depends on netdevice driver callbacks; enabling the option only provides framework support.
- `TLS_TOE` is described as incompatible with normal Linux networking stack semantics, so it is a specialized option.

## Test/Build Signals

- Build matrix should include `TLS=n`, `TLS=m`, `TLS=y`, and `TLS_DEVICE=y` with `TLS` enabled.
- Enabling `TLS_DEVICE` should add `tls_device.o` and `tls_device_fallback.o` through the Makefile.
- `TLS_TOE=y` should add the TOE object without requiring `TLS_DEVICE`.
