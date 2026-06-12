# Research: sources/linux/drivers/tty/hvc/hvc_rtas.c

## Purpose
This file implements an HVC backend using IBM RTAS terminal services. It exposes RTAS `put-term-char` and `get-term-char` as HVC console and tty operations.

## Important APIs/data structures
The key state is `hvc_rtas_dev` plus cached RTAS service tokens `rtascons_put_char_token` and `rtascons_get_char_token`. `hvc_rtas_get_put_ops` maps `get_chars` and `put_chars` to RTAS calls. The fixed vterm identifier is `hvc_rtas_cookie`.

## Control flow
`hvc_rtas_console_init()` runs early, resolves both RTAS tokens, calls `hvc_instantiate()`, and adds preferred console `hvc0`. Later `hvc_rtas_init()` resolves tokens if needed, allocates the HVC tty with `hvc_alloc()`, and stores the returned device pointer. Read and write loops issue RTAS calls byte by byte until a call fails or the requested count is satisfied.

## Dependencies
It depends on `asm/rtas.h`, Linux console/init/error helpers, and the HVC core.

## Integration points
The file integrates with the HVC core via `hv_ops`; it does not use IRQ notification, modem control, or flush callbacks. It also integrates with console selection through `add_preferred_console()`.

## Risks
RTAS services may be absent, in which case both console and tty init fail. Byte-at-a-time RTAS calls can be slow. `BUG_ON(hvc_rtas_dev)` assumes a single device instance.

## Test/build signals
Build coverage requires RTAS headers and PowerPC platform support. Runtime signals include token discovery, preferred `hvc0` console registration, `hvc_alloc()` success, and readable/writable terminal traffic through RTAS.
