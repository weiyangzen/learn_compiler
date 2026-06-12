# Research: sources/linux/drivers/net/dsa/mv88e6xxx/hwtstamp.h

## Purpose
`hwtstamp.h` defines PTP and per-port timestamp register offsets, timestamp status bits, and the public hardware timestamping API. It also provides no-op or `-EOPNOTSUPP` inline stubs when mv88e6xxx PTP support is not built.

## Important APIs/data structures
The header defines global PTP registers such as `MV88E6XXX_PTP_ETHERTYPE`, `MV88E6XXX_PTP_MSGTYPE`, `MV88E6165_PTP_CFG`, and `MV88E6341_PTP_CFG`; per-port registers such as `MV88E6XXX_PORT_PTP_CFG0`, arrival/departure status/time/sequence registers; and timestamp validity/status masks. Prototypes cover hwtstamp set/get, RX/TX timestamp hooks, timestamp info, worker setup/free, port enable/disable, and 6165 global enable/disable.

## Control flow
The header controls compile-time behavior with `CONFIG_NET_DSA_MV88E6XXX_PTP`. When enabled, real functions are declared. When disabled, callers compile against inline stubs that report unsupported timestamping and leave setup/free as no-ops.

## Dependencies
It includes `chip.h` and relies on DSA, SKB, PTP, hwtstamp, and netlink types available through the driver include context. The constants are consumed by `hwtstamp.c` and PTP-related setup code.

## Integration points
DSA switch ops and PTP setup include this header to wire timestamp callbacks conditionally. Global2 AVB/PTP register access uses these offsets during hardware configuration and timestamp capture.

## Risks
Register status names include historical typos such as `OVERWITTEN`, but the values are what matter. Conditional stubs must stay signature-compatible with the real functions. Changing register offsets or masks affects timestamp setup and capture across all PTP-capable chips.

## Test/build signals
Build with PTP enabled should compile the real `hwtstamp.c` functions; build without PTP should compile callers against the inline stubs. Runtime signals are timestamp capability exposure and correct RX/TX timestamp capture when enabled, and clean `-EOPNOTSUPP` behavior when disabled.
