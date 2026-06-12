# Research: sources/linux/drivers/media/rc/keymaps/Kconfig

## Purpose
`sources/linux/drivers/media/rc/keymaps/Kconfig` defines the Kconfig switch for compiling the media remote-controller keymap tables. The `RC_MAP` tristate lets kernels include these keymaps built-in, as modules, or omit them when userspace loads maps through tools such as `ir-keytable`.

## Important APIs/Data Structures
- `config RC_MAP`: tristate option named "Compile Remote Controller keymap modules".
- Dependency: `depends on RC_CORE`, so the keymap table build is only available when the rc-core subsystem is enabled.
- Default: `default y`, preserving the traditional in-kernel availability of the bundled keymap tables.
- Help text documents the userspace alternative through the v4l-utils `ir-keytable` program.

## Control Flow
- Kconfig has declarative rather than runtime control flow: menu configuration resolves `RC_MAP` based on `RC_CORE`, user selection, and the default.
- The resolved value feeds the keymaps Makefile through `obj-$(CONFIG_RC_MAP)`, deciding whether the listed keymap objects are built.
- When disabled, driver code can still work with userspace-provided maps, but the in-kernel keymap registry will not contain these compiled tables.

## Dependencies
- Depends directly on `RC_CORE` because the keymaps use rc-core data structures and registration APIs.
- Relates to v4l-utils only operationally; no build-time dependency on that package is introduced here.
- The Makefile in the same directory consumes `CONFIG_RC_MAP` to select object files.

## Integration Points
- Kernel configuration UIs expose this option under the media rc-core area.
- Distribution kernels normally leave it enabled so common TV tuner and receiver drivers can resolve default map names without userspace intervention.
- Minimal kernels can disable it to reduce built-in/module count and shift keymap loading to userspace.

## Risks
- Disabling `RC_MAP` can make drivers that name a default `RC_MAP_*` appear to lack remote-control mappings until userspace supplies one.
- The help text mentions an external URL and userspace package; it can become stale independently of kernel build behavior.
- Because the option defaults to `y`, new keymap files added to the Makefile will be built unless explicitly excluded by configuration.

## Test/Build Signals
- Build matrix signal: `CONFIG_RC_CORE=n` hides/disables this option; `CONFIG_RC_CORE=y/m` allows `RC_MAP=y/m/n`.
- With `CONFIG_RC_MAP=y`, keymap objects from `Makefile` should link into the kernel image or rc-core area as configured by the surrounding media build.
- With `CONFIG_RC_MAP=m`, keymap objects should build as modules where supported.
- With `CONFIG_RC_MAP=n`, the keymap object list should not be compiled, and userspace map loading becomes the expected validation path.
