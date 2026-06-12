# Research: sources/gcc/lto-plugin/Makefile.am

## Purpose

`sources/gcc/lto-plugin/Makefile.am` is the authored Automake input for building GCC's `liblto_plugin.la` shared module in the `lto-plugin` subdirectory. It defines how the plugin is compiled, how versioned or regex-based symbol exports are selected, how `libiberty` is linked in, and how the resulting plugin is copied into GCC's build tree under a target- and version-specific `libexec` path.

## Important APIs/Data Structures

- Automake variables:
  - `ACLOCAL_AMFLAGS = -I .. -I ../config` extends aclocal macro search paths into the parent and shared config macro directories.
  - `AUTOMAKE_OPTIONS = no-dependencies` disables Automake-generated dependency tracking for this directory.
  - `libexecsub_LTLIBRARIES = liblto_plugin.la` declares the libtool module target.
  - `liblto_plugin_la_SOURCES = lto-plugin.c` defines the single compilation unit.
  - `liblto_plugin_la_LDFLAGS`, `liblto_plugin_la_LIBADD`, and `liblto_plugin_la_DEPENDENCIES` control final link behavior.
- Derived path variables:
  - `gcc_version := $(shell @get_gcc_base_ver@ $(top_srcdir)/../gcc/BASE-VER)` computes the base GCC version from `BASE-VER`.
  - `libexecsubdir := $(libexecdir)/gcc/$(real_target_noncanonical)/$(gcc_version)$(accel_dir_suffix)` determines the final runtime install path embedded in the module install rules.
  - `gcc_build_dir = @gcc_build_dir@` and `in_gcc_libs = $(foreach lib, $(libexecsub_LTLIBRARIES), $(gcc_build_dir)/$(lib))` define mirror targets inside the GCC build tree.
- Toolchain flag variables:
  - `AM_CPPFLAGS`, `AM_CFLAGS`, `AM_LDFLAGS`, `AM_LIBTOOLFLAGS`, and `LTLDFLAGS` combine configure-time substitutions with local policy.
  - `override CFLAGS` and `override LDFLAGS` explicitly filter out `-fsanitize=address` and `-fsanitize=hwaddress`.
- Symbol export controls:
  - `version_arg` and `version_dep` are chosen by the `LTO_PLUGIN_USE_SYMVER`, `LTO_PLUGIN_USE_SYMVER_GNU`, and `LTO_PLUGIN_USE_SYMVER_SUN` conditionals.
  - Fallback export mode uses `-export-symbols-regex onload`, exposing the plugin entrypoint pattern when linker version scripts are unavailable.
- `libiberty` selection state:
  - `libiberty`, `libiberty_noasan`, and `libiberty_pic` point at alternative archive variants.
  - Nested `$(if $(wildcard ...))` expressions choose the preferred archive and whether it must be passed through `-Wc,`.

## Control Flow

1. Configure substitutions populate compiler, linker, target, and directory values before `automake` generates `Makefile.in`.
2. During `make`, `gcc_version` is computed from the neighboring GCC source tree's `BASE-VER`.
3. `liblto_plugin.la` is compiled from `lto-plugin.c` with local warning flags, CET host flags, and a `BASE_VERSION` preprocessor definition.
4. The link step applies libtool's module mode, forces `-avoid-version`, overrides the install `bindir` to `$(libexecsubdir)`, and appends symbol export controls.
5. `libiberty` linkage is selected dynamically:
   - Prefer `noasan/libiberty.a`.
   - Otherwise prefer `pic/libiberty.a`.
   - Otherwise fall back to the plain archive and adjust link flags accordingly.
6. `all-local: $(in_gcc_libs)` adds a post-build phase beyond the standard Automake `all` target.
7. The pattern rule `$(in_gcc_libs) : $(gcc_build_dir)/%: %` inspects each built libtool archive by sourcing its generated `.la` file and checking whether `dlname` is set.
8. If `dlname` is empty, the rule warns that the artifact is static and skips copying. Otherwise it creates `$(gcc_build_dir)` and installs the plugin into the mirrored GCC build-tree location with libtool's install mode.

## Dependencies

- Source/build dependencies visible in the file:
  - `lto-plugin.c`
  - `$(srcdir)/lto-plugin.map` when symbol versioning is enabled
  - `$(top_srcdir)/../gcc/BASE-VER`
  - `$(top_srcdir)/../libtool-ldflags`
  - `$(with_libiberty)/libiberty.a`
  - `$(with_libiberty)/noasan/libiberty.a`
  - `$(with_libiberty)/pic/libiberty.a`
- Configure-provided substitutions consumed here:
  - `@get_gcc_base_ver@`
  - `@target_noncanonical@`
  - `@gcc_build_dir@`
  - `@ac_lto_plugin_warn_cflags@`
  - `@ac_lto_plugin_ldflags@`
  - `@ac_lto_plugin_extra_ldflags@`
  - `$(lt_host_flags)` and `$(CET_HOST_FLAGS)`
- Build tools assumed by the rules:
  - `make`, `sh`, `libtool`, `install`, `mkinstalldirs`, compiler driver `$(CCLD)`, and shell support for GNU make functions like `foreach`, `if`, `wildcard`, and `filter-out`.

## Integration Points

- Integrates with GCC's versioning and layout by deriving `gcc_version` from `../gcc/BASE-VER` and placing outputs under `$(libexecdir)/gcc/...`.
- Integrates with the top-level configure process through many `@...@` substitutions and Automake conditionals.
- Integrates with libtool's `.la` metadata model by sourcing built `.la` files to inspect `dlname` and by using libtool install mode for the copy into `gcc_build_dir`.
- Integrates with the shared `libiberty` build artifacts from another part of the GCC tree rather than building its own convenience library locally.
- Integrates with host linker capabilities through the `LTO_PLUGIN_USE_SYMVER_*` conditionals, selecting GNU or Sun style version-script syntax when available.

## Risks

- The build relies on shelling out to `@get_gcc_base_ver@` and reading `../gcc/BASE-VER`; tree layout changes can break version derivation.
- Filtering out AddressSanitizer and HWAddressSanitizer is intentional for plugin compatibility, but it means sanitizer-based diagnostics do not apply to this module build.
- The `libiberty` selection logic depends on archive presence in sibling directories and can silently change behavior based on whichever variant exists.
- The post-build copy rule depends on sourcing generated `.la` files in the shell; malformed or unexpected `.la` contents could disrupt the copy step.
- `AUTOMAKE_OPTIONS = no-dependencies` reduces generated dependency-tracking support, increasing the chance of stale incremental builds if headers change outside explicit rebuild triggers.
- Symbol export behavior diverges across hosts: version scripts are preferred, but fallback regex export may behave differently on some linkers.

## Test/Build Signals

- Positive build signals:
  - Successful creation of `liblto_plugin.la`.
  - Successful population of `$(gcc_build_dir)/liblto_plugin.la` via `all-local`.
  - Presence of a non-empty `dlname` in the built `.la` file, indicating a dynamic plugin rather than a static artifact.
- Warning/failure signals embedded in the rules:
  - `WARNING: $* is static, not copying to $@` indicates the artifact was not suitable for runtime plugin installation.
  - Missing `libiberty` variants or `lto-plugin.map` dependencies will surface as link or dependency failures.
  - Failure of `$(top_srcdir)/../libtool-ldflags $(LDFLAGS)` would corrupt `LTLDFLAGS` and likely break the final link command.
- There are no explicit test targets in this file; validation is build-oriented and tied to the successful compilation, linking, and mirror-install stages.
