# Research: sources/linux/include/linux/olpc-ec.h

## Purpose
Declares the OLPC embedded-controller command interface, SCI source bits, wakeup control helpers, and driver registration hook.

## Important APIs/data structures
`struct olpc_ec_driver` provides suspend/resume hooks, an `ec_cmd` transport callback, and wakeup capability flag. Constants define EC commands and SCI source masks. APIs include `olpc_ec_driver_register`, `olpc_ec_cmd`, wakeup set/clear, SCI mask/query helpers, `olpc_ec_wakeup_available`, and `xo1_do_sleep` when enabled.

## Control flow
The platform EC driver registers transport callbacks; clients issue command bytes with input/output buffers, manipulate wakeup masks, query SCI sources, and use platform sleep support on XO-1.

## Dependencies
Depends on bit helpers, platform devices, errno stubs, and `CONFIG_OLPC_EC`.

## Integration points
Integrates OLPC board support, power management, WLAN/DCON/battery SCI handling, and embedded-controller command transport.

## Risks
Command buffers must match EC firmware expectations, and SCI bit meanings differ across XO generations. Stub builds return `-ENODEV` or false, so clients need fallback behavior.

## Test/build signals
Build signals are OLPC platform code compiling with and without EC support. Runtime signals include firmware revision reads, SCI queries, wakeup mask changes, and suspend/resume EC callbacks.
