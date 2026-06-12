# Research: sources/linux/tools/testing/selftests/powerpc/mce/vas-api.h

## Purpose
Provides the minimal VAS user API definitions needed by the MCE real-address error injection test.

## Important APIs/Data Structures
Defines `VAS_MAGIC`, `VAS_TX_WIN_OPEN`, `VAS_TX_WIN_FLAG_QOS_CREDIT`, and `struct vas_tx_win_open_attr` fields such as version, vas id, reserved bytes, and flags.

## Control Flow
User code fills `vas_tx_win_open_attr`, passes it to `ioctl(fd, VAS_TX_WIN_OPEN, ...)`, then maps and uses the resulting send window.

## Dependencies
Includes `<linux/types.h>` and `<asm/ioctl.h>` for fixed-width kernel types and ioctl encoding.

## Integration Points
Used by `inject-ra-err.c` to avoid relying on external installed kernel headers beyond the basic ioctl/type includes.

## Risks
If the local definition diverges from the running kernel ABI, ioctl calls can fail or misinterpret fields. The header intentionally covers only the subset required by the tests.

## Test/Build Signals
Compile success with `inject-ra-err.c` and successful `VAS_TX_WIN_OPEN` at runtime indicate the ABI definition matches the test environment.
