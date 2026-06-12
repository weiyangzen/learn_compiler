# Research: sources/linux/drivers/net/ppp/Kconfig

## Purpose
This Kconfig file defines the configurable PPP driver family: the generic PPP core, optional compression/encryption modules, packet filtering, multilink support, PPP-over transports, and TTY-backed async/sync PPP channels.

## Important APIs/Data Structures
- `config PPP` enables the generic PPP driver and selects `SLHC` for Van Jacobson TCP header compression.
- `config PPP_BSDCOMP`, `PPP_DEFLATE`, and `PPP_MPPE` select optional CCP compression/encryption backends.
- `config PPP_FILTER` enables BPF-based pass and active filters in the generic driver.
- `config PPP_MULTILINK` enables RFC 1990 multilink bundle logic.
- `config PPP_ASYNC` and `PPP_SYNC_TTY` enable TTY line-discipline channel modules under `if TTY`.
- `config PPPOE_HASH_BITS` is derived from a choice controlling PPPoE hash table size.

## Control Flow
There is no runtime control flow. The file controls which PPP source files build, which dependencies are selected, and which optional code blocks in `ppp_generic.c` are compiled through `CONFIG_PPP_FILTER` and `CONFIG_PPP_MULTILINK`.

## Dependencies
- `PPP` selects `SLHC`.
- `PPP_DEFLATE` selects `ZLIB_INFLATE` and `ZLIB_DEFLATE`.
- `PPP_MPPE` selects `CRYPTO_LIB_ARC4` and `CRYPTO_LIB_SHA1`.
- `PPPOATM` depends on `ATM`; `PPTP` depends on `NET_IPGRE_DEMUX`; `PPPOL2TP` depends on `L2TP`.
- `PPP_ASYNC` and `PPP_SYNC_TTY` are available only when `TTY` is enabled; `PPP_ASYNC` selects `CRC_CCITT`.

## Integration Points
- `sources/linux/drivers/net/ppp/Makefile` consumes these symbols to select `ppp_generic.o`, TTY channel modules, compressor modules, and PPP-over transport objects.
- `ppp_generic.c` uses `CONFIG_PPP_FILTER` and `CONFIG_PPP_MULTILINK` to include filtering and multilink paths.
- Module aliases in compressor and TTY channel files allow PPP userspace and the generic driver to request specific optional modules at runtime.

## Risks
- Enabling the generic PPP core alone is not sufficient for common serial PPP use; async or sync TTY support must also be selected.
- Compression options can be built independently of actual peer support, so negotiation failures are expected and should not be treated as build problems.
- `PPP_BSDCOMP` help says the code will always be built as a module, but the symbol is still tristate and the actual build behavior is determined by the surrounding kernel build rules.

## Test/Build Signals
- Matrix builds should cover `PPP=y/m`, async and sync TTY modules, each compressor module, `PPP_FILTER`, `PPP_MULTILINK`, and PPP-over transports with their dependencies enabled.
- Expected module names include `ppp_generic`, `ppp_async`, `ppp_synctty`, `bsd_comp`, `ppp_deflate`, and `ppp_mppe`.
