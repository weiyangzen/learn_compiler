# Research: sources/linux/tools/testing/selftests/powerpc/mce/inject-ra-err.c

## Purpose
Injects a VAS/NX real-address error and verifies the process receives and handles the expected machine-check-related fault path.

## Important APIs/Data Structures
Defines `sigbus_handler()`, `test_ra_error()`, and `main()`. Uses `struct vas_tx_win_open_attr` and `VAS_TX_WIN_OPEN` from `vas-api.h`.

## Control Flow
The test installs a SIGBUS handler, opens the relevant VAS/NX device, issues the transmit-window ioctl, maps the paste area, triggers the error path, and checks whether the expected signal/fault handling occurs.

## Dependencies
Uses file/ioctl/mmap/signal libc APIs, local `vas-api.h`, and `utils.h` harness helpers.

## Integration Points
Built by the mce Makefile and focused on kernel machine-check behavior exposed through the user-mode VAS interface.

## Risks
Requires specific PowerPC hardware, kernel VAS support, and accessible device nodes. Unexpected signal delivery or permissions can produce skips or environment failures rather than kernel-regression evidence.

## Test/Build Signals
Build signal is `inject-ra-err`; runtime pass indicates the injected RA error reaches the expected SIGBUS path and cleanup completes.
