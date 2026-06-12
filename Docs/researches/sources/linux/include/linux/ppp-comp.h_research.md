# Research: sources/linux/include/linux/ppp-comp.h

## Purpose
Defines the kernel interface for PPP compression and decompression modules.

## Important APIs/data structures
`struct compressor` is a callback table for CCP protocol number, compressor/decompressor allocation, init, reset, packet compression, decompression, incompressible-packet updates, stats, module owner, and extra skb headroom. Constants select built-in algorithm support defaults and define `DECOMP_ERROR` versus `DECOMP_FATALERROR`. APIs are `ppp_register_compressor()` and `ppp_unregister_compressor()`.

## Control flow
Compression modules register a `compressor`; PPP negotiates options, allocates TX/RX state, initializes it, calls packet transform callbacks, gathers stats, resets state, and unregisters on module exit.

## Dependencies
Includes UAPI PPP compression definitions and references `struct compstat` and `struct module`.

## Integration points
Used by PPP generic code and algorithm modules such as BSD-Compress or Deflate.

## Risks
Return-code distinction affects CCP reset behavior. Module owner and state allocation/free callbacks must be correct to avoid use-after-unload or leaks. Buffer sizes and `comp_extra` must match algorithm requirements.

## Test/build signals
Build PPP compression modules. Runtime signals include successful CCP negotiation, compressed traffic, decompression error handling, stats reporting, and module unload after unregister.
