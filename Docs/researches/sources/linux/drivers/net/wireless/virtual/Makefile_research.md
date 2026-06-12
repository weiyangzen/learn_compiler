# Research: sources/linux/drivers/net/wireless/virtual/Makefile

## Purpose
`Makefile` wires the virtual wireless driver Kconfig symbols to kernel build objects. It builds the mac80211 simulator and virt_wifi wrapper when their respective configuration options are enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_MAC80211_HWSIM) += mac80211_hwsim.o` adds the mac80211 hardware simulator object as built-in or module according to the tristate value.
- `obj-$(CONFIG_VIRT_WIFI) += virt_wifi.o` adds the virt_wifi object as built-in or module according to the tristate value.
- The `obj-$()` Kbuild pattern is the key build-system API in this file.

## Control Flow
There is no runtime control flow. During the kernel build, Kbuild expands each `obj-$(CONFIG_...)` assignment. If the symbol is `y`, the object is linked into the built-in object list for this directory. If it is `m`, the object is built as a module. If it is unset, the object is omitted.

## Dependencies
- Depends on `CONFIG_MAC80211_HWSIM` and `CONFIG_VIRT_WIFI` being defined by the sibling `Kconfig`.
- Depends on the presence of `mac80211_hwsim.c` and `virt_wifi.c` in the same directory, which compile into the named `.o` files.
- Inherits all higher-level Kbuild context from the parent wireless driver makefiles.

## Integration Points
- The sibling `Kconfig` controls when the two symbols can be selected.
- Parent `drivers/net/wireless` build files include this directory so these object assignments can participate in the kernel build.
- Module names exposed to users follow the object names: `mac80211_hwsim` and `virt_wifi`.

## Risks
- If a config symbol or object filename is renamed in C/Kconfig without updating this file, the driver silently stops building or Kbuild fails with a missing target.
- The file does not express additional per-object dependencies; dependency correctness is entirely in Kconfig and source includes.
- Built-in/module behavior follows tristate values, so initialization and cleanup code in the C files must support both forms.

## Test/Build Signals
- `CONFIG_MAC80211_HWSIM=m` should produce a `mac80211_hwsim.ko` module; `=y` should link it built-in.
- `CONFIG_VIRT_WIFI=m` should produce a `virt_wifi.ko` module; `=y` should link it built-in.
- `CONFIG_*` unset should omit the corresponding object without build warnings.
