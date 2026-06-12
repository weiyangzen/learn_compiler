# Research: sources/linux/net/sctp/Kconfig

## Purpose

`Kconfig` defines build-time configuration for Linux SCTP protocol support, SCTP debug object counts, default cookie authentication policy, and inet-diag support for SCTP sockets.

## Important APIs/Data Structures

- `menuconfig IP_SCTP` is the main tristate enabling SCTP protocol support when `INET` is available.
- `CONFIG_SCTP_DBG_OBJCNT` enables object allocation counters visible through procfs.
- `CONFIG_SCTP_DEFAULT_COOKIE_HMAC_SHA256` and `CONFIG_SCTP_DEFAULT_COOKIE_HMAC_NONE` form a choice for the default cookie HMAC method.
- `CONFIG_INET_SCTP_DIAG` is a tristate controlled by `INET_DIAG` for SCTP socket monitoring.

## Control Flow

When `IP_SCTP` is disabled, the nested SCTP options are not offered. Enabling SCTP selects crypto SHA-1/SHA-256 helper libraries, crypto utility helpers, CRC32C networking support, and UDP tunnel support. Within the SCTP menu, users can independently enable object-count debugging, select the default cookie HMAC choice, and build SCTP inet-diag support when inet-diag is available.

## Dependencies

`IP_SCTP` depends on `INET` and selects `CRYPTO_LIB_SHA1`, `CRYPTO_LIB_SHA256`, `CRYPTO_LIB_UTILS`, `NET_CRC32C`, and `NET_UDP_TUNNEL`. `SCTP_DBG_OBJCNT` depends on `PROC_FS`. `INET_SCTP_DIAG` depends on `INET_DIAG` and defaults to the inet-diag tristate.

## Integration Points

The symbols drive object selection in `sources/linux/net/sctp/Makefile`. `IP_SCTP` builds the core `sctp.o`, `INET_SCTP_DIAG` builds `sctp_diag.o`, and optional symbols add proc/sysctl/IPv6/object-count support through Makefile conditionals or other SCTP code.

## Risks

Changing selected crypto or CRC dependencies can create missing symbols in SCTP authentication, cookie handling, or checksum code. The default cookie HMAC choice influences runtime security defaults when sysctl does not override the setting. Debug object counting depends on procfs and should not be assumed present in production builds.

## Test/Build Signals

Build signals include `CONFIG_IP_SCTP=y/m` producing SCTP protocol objects, `CONFIG_INET_SCTP_DIAG=y/m` producing the diagnostic module, and `CONFIG_SCTP_DBG_OBJCNT=y` enabling procfs object-count support. Configuration tests should verify the SHA256 default is selected unless the user explicitly chooses no cookie HMAC.
