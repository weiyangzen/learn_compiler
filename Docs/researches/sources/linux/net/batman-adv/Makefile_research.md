# Research: sources/linux/net/batman-adv/Makefile

## Purpose
The BATMAN-adv Makefile defines the composite `batman-adv` module/built-in object and maps Kconfig feature symbols to object files.

## Important APIs/Data Structures
The key build variables are `obj-$(CONFIG_BATMAN_ADV) += batman-adv.o`, unconditional `batman-adv-y` entries, conditional `batman-adv-$(CONFIG_...)` entries, and `CFLAGS_trace.o := -I$(src)`.

## Control Flow
At build time, kbuild combines all selected objects into `batman-adv.o`. Core routing objects include `bat_algo.o`, `bat_iv_ogm.o`, interface/mesh/netlink/originator/routing/send/translation/tvlv components. BATMAN V adds `bat_v.o`, `bat_v_elp.o`, and `bat_v_ogm.o`. Optional features add BLA, DAT, multicast, debug log, and trace support.

## Dependencies
The file depends on Kconfig symbols from `Kconfig` and on source files across the BATMAN-adv directory. `trace.o` receives an include path override for generated/local trace header inclusion.

## Integration Points
The Makefile is the build integration point for the algorithm files researched in this work item: `bat_algo.o`, `bat_iv_ogm.o`, `bat_v.o`, and `bat_v_elp.o`. It also shows that BATMAN IV is always built when BATMAN_ADV is enabled, while BATMAN V is conditional.

## Risks
Missing or stale object entries cause unresolved symbols or dead code. Conditional BATMAN V compilation must match header stubs in `bat_v.h`. Trace include flags are fragile if trace headers move.

## Test/Build Signals
Build `M=net/batman-adv` or full kernel with feature combinations. Good signals are correct object inclusion for selected Kconfig options, no unresolved BATMAN V symbols when disabled, and successful trace build when `CONFIG_BATMAN_ADV_TRACING=y`.
