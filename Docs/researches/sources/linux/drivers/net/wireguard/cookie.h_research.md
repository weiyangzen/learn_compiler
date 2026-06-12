# Research: sources/linux/drivers/net/wireguard/cookie.h

## Purpose
`cookie.h` declares WireGuard's cookie checker and per-peer cookie state, MAC validation result enum, and public functions for initializing, validating, generating, and consuming handshake cookie data.

## Important APIs/data structures
`struct cookie_checker` contains the responder secret, precomputed cookie-encryption key, precomputed MAC1 key, secret birthdate, secret lock, and owning WireGuard device. `struct cookie` stores per-peer cookie birthdate, validity flag, cookie bytes, last sent MAC1 state, cookie decryption key, MAC1 key, and lock. `enum cookie_mac_state` distinguishes invalid MAC, valid MAC without cookie, valid cookie but ratelimited, and fully valid cookie.

## Control flow
The header has no executable flow. It defines the API implemented by `cookie.c` and called by WireGuard handshake send/receive code.

## Dependencies
It depends on WireGuard message definitions for sizes and cookie message structures, Linux rw semaphores, `struct wg_peer`, `struct wg_device`, `struct sk_buff`, and fixed Noise/WireGuard constants from included headers.

## Integration points
WireGuard device initialization creates a `cookie_checker`, peer initialization creates a `cookie`, and handshake paths call the declared functions to handle MAC/cookie protection.

## Risks
The structures contain secret material and must be zeroed/initialized as implemented by callers. Timing and validity fields depend on constants from message/timer code. API callers must hold any documented locks, especially for static identity precomputation.

## Test/build signals
Build signals include successful compilation of handshake code using these prototypes. Runtime signals include correct enum handling in receive paths and stable cookie state under concurrent handshake traffic.
