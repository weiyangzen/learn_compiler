# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/chtls/Makefile

## Purpose
This Makefile builds the Chelsio inline TLS TOE driver object when `CONFIG_CRYPTO_DEV_CHELSIO_TLS` is enabled.

## Important APIs/Data Structures
- `ccflags-y` adds include paths for the Chelsio `cxgb4` Ethernet driver and Chelsio crypto driver headers.
- `obj-$(CONFIG_CRYPTO_DEV_CHELSIO_TLS) += chtls.o` gates the module/object on the TLS crypto device config.
- `chtls-objs` combines `chtls_main.o`, `chtls_cm.o`, `chtls_io.o`, and `chtls_hw.o`.

## Control Flow
Kbuild includes this file when descending into the CHTLS directory. If the config symbol is enabled, it compiles the four implementation files and links them into `chtls.o`.

## Dependencies
The include paths are required because the source files include Chelsio adapter, firmware, crypto, and CPL headers outside this directory. The object depends on kernel TLS TOE support and Chelsio crypto configuration through Kconfig, although this file only references `CONFIG_CRYPTO_DEV_CHELSIO_TLS`.

## Integration Points
This is the build integration point for the CHTLS driver. It determines which C files provide the module's registration, connection management, I/O, and hardware key programming pieces.

## Risks
Missing include paths would surface as unresolved Chelsio header errors. Omitting one object from `chtls-objs` would leave exported intra-driver symbols unresolved, such as `chtls_sendmsg()`, `chtls_listen_start()`, or `chtls_setkey()`.

## Test/Build Signals
A successful build of `CONFIG_CRYPTO_DEV_CHELSIO_TLS=m` should produce `chtls.ko` or a linked built-in object containing all four listed object files. Build failures here are usually missing config dependencies or header path drift.
