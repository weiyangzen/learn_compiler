# Research: sources/linux/tools/power/x86/intel-speed-select/Makefile

## Purpose

This Makefile builds, installs, and cleans the `intel-speed-select` userspace utility from the Linux tools tree. It configures compiler and linker flags for libnl, prepares local symlinks to required UAPI headers, delegates object construction to the kernel tools build system, links the final binary, and installs it under `$(bindir)`.

## Important APIs and Data Structures

The main public make targets are `all`, `prepare`, `clean`, and `install`. `all` builds `$(OUTPUT)intel-speed-select`; `prepare` ensures generated include symlinks exist; `clean` removes the binary, local generated header symlinks, object files, and dependency files; `install` copies built programs into `$(DESTDIR)$(bindir)`.

Key variables are `bindir`, `srctree`, `OUTPUT`, `CC`, `LD`, `CFLAGS`, `LDFLAGS`, `ALL_TARGETS`, `ALL_PROGRAMS`, and `ISST_IN`. `ALL_TARGETS` contains `intel-speed-select`, and `ALL_PROGRAMS` maps targets into the output directory.

`NL3_CFLAGS` is populated from `pkg-config --cflags libnl-3.0` when available, with a fallback include path of `-I/usr/include/libnl3`. `CFLAGS` are overridden to add optimization, warnings, debug symbols, `_GNU_SOURCE`, the generated include directory, and libnl include flags. `LDFLAGS` are overridden to link `-lnl-genl-3 -lnl-3`.

## Control Flow

The Makefile first includes `../../../scripts/Makefile.include`. If `srctree` is not supplied by the caller, it walks four directory levels upward from `$(CURDIR)` to infer the source tree root. It disables make built-in rules through `MAKEFLAGS += -r`.

After establishing libnl flags and target variables, it exports build variables and includes `$(srctree)/tools/build/Makefile.include`, which provides the kernel tools build macros used by the subdirectory build invocation.

`prepare` creates `$(OUTPUT)include/linux` and symlinks `include/uapi/linux/isst_if.h` and `include/uapi/linux/thermal.h` into that generated include tree. `$(ISST_IN)` depends on `prepare` and `FORCE`, then invokes the kernel tools build system with `$(MAKE) $(build)=intel-speed-select`. The final binary link rule uses `$(CC) $(CFLAGS) $< $(LDFLAGS) -o $@`.

`clean` removes built programs and generated include symlinks, then deletes object and dependency files below `$(OUTPUT)` or the current directory. `install` ensures the destination binary directory exists and installs every program from `ALL_PROGRAMS`.

## Dependencies

The build depends on the Linux kernel tools build infrastructure, specifically `../../../scripts/Makefile.include` and `$(srctree)/tools/build/Makefile.include`.

It depends on UAPI headers `../../../../include/uapi/linux/isst_if.h` and `../../../../include/uapi/linux/thermal.h`, exposed to the local build as symlinks under `$(OUTPUT)include/linux`.

External library dependencies are libnl generic netlink and core libnl, discovered with `pkg-config` when possible and linked through `-lnl-genl-3 -lnl-3`. If pkg-config is unavailable, the Makefile assumes headers live in `/usr/include/libnl3`.

## Integration Points

The Makefile is integrated with the broader Linux tools build conventions through `srctree`, `OUTPUT`, `$(build)=intel-speed-select`, quiet link variables, generated dependency files, and toolchain variables supplied by the parent build.

The generated include symlinks let userspace sources include Linux UAPI headers through `#include <linux/...>` while building outside the kernel tree. Installation integrates with packaging or manual installs through `DESTDIR` and `bindir`.

## Risks

The fallback `NL3_CFLAGS = -I/usr/include/libnl3` is distribution-specific and may fail on systems with libnl installed elsewhere. Link failure is likely if `libnl-genl-3` or `libnl-3` development packages are missing.

The header symlink rules use paths relative to `CURDIR`; unusual invocation directories or out-of-tree arrangements may break if `srctree` and `CURDIR` do not match expectations.

`clean` uses `find $(or $(OUTPUT),.)`, so an empty `OUTPUT` cleans object and dependency files under the current directory. That matches local build behavior but should be considered when invoking from a shared tree.

## Test and Build Signals

The primary build signal is `make -C sources/linux/tools/power/x86/intel-speed-select` successfully producing `intel-speed-select` or `$(OUTPUT)intel-speed-select`.

Dependency readiness can be checked by successful `pkg-config --cflags libnl-3.0` or by confirming headers under `/usr/include/libnl3` and linkable `libnl-genl-3` and `libnl-3` libraries. A successful build also confirms that the UAPI header symlinks under `$(OUTPUT)include/linux` were created.

`make clean` should remove the binary, generated include symlinks, object files, and dependency files. `make install DESTDIR=<staging>` should place the binary under `<staging>/usr/bin` unless `bindir` is overridden.
