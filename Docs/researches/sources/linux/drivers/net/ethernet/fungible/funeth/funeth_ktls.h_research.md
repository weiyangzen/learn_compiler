# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth_ktls.h

## Purpose
`funeth_ktls.h` defines the small kTLS interface shared by Fungible netdev setup and Tx code. It provides the per-socket TX context shape and conditional declarations or stubs depending on whether kernel TLS device offload is enabled.

## Important APIs/Data Structures
- `struct fun_ktls_tx_ctx` stores the hardware TLS id (`__be64 tlsid`) and next expected TCP sequence (`u32 next_seq`) for a TX offloaded socket.
- `fun_ktls_init()` initializes optional netdev kTLS offload support.
- `fun_ktls_cleanup()` destroys the per-port kTLS resource.
- When `CONFIG_TLS_DEVICE` is disabled, inline no-op stubs are provided.

## Control Flow
The header itself has no runtime control flow. At compile time, `IS_ENABLED(CONFIG_TLS_DEVICE)` selects either real declarations backed by `funeth_ktls.c` or no-op stubs. The Tx path includes this header so it can read `struct fun_ktls_tx_ctx` when TLS device offload is compiled in.

## Dependencies
- Requires `<net/tls.h>` for kTLS types and helpers.
- Forward-declares `struct funeth_priv` to avoid pulling in full driver-private definitions.
- The context layout must match the size expected by the TLS core's driver context allocation.

## Integration Points
- `funeth_main.c` uses the init and cleanup functions during netdev lifecycle.
- `funeth_tx.c` reads `fun_ktls_tx_ctx` for TLS id and sequence tracking when emitting TLS descriptors.
- EtHTool statistics indirectly depend on TLS counters updated by the implementation.

## Risks
- The enabled declaration returns `int`, while the disabled stub is declared `void`; this is harmless for current ignored-return call sites but fragile if callers start checking the return value under all configs.
- Context layout changes must remain compatible with socket TLS driver context usage.
- Including `<net/tls.h>` exposes this header to TLS API changes.

## Test/Build Signals
- Compile matrix should include `CONFIG_TLS_DEVICE=y/m` and disabled builds.
- Static build checks should confirm `funeth_tx.c` does not reference TLS-only helpers outside `IS_ENABLED(CONFIG_TLS_DEVICE)` guarded code.
- Runtime validation is through kTLS offload setup and teardown on a netdev.
