# Research: sources/linux/arch/mips/include/asm/prom.h

## Purpose
This header exposes the MIPS PROM and device-tree bootstrap interface. It abstracts early firmware-provided machine identification and, when enabled, the Open Firmware / flattened device-tree initialization hooks.

## Important APIs/Data Structures
Important APIs are `device_tree_init()`, `__dt_setup_arch(void *bph)`, `__dt_register_buses(const char *bus0, const char *bus1)`, `mips_get_machine_name()`, and `mips_set_machine_name(const char *name)`. The `struct boot_param_header` type is forward declared for callers that pass firmware DT blobs.

## Control Flow
Compile-time control splits behavior on `CONFIG_USE_OF`. When enabled, callers can initialize device-tree state and register bus matchers during boot. When disabled, `device_tree_init()` becomes an empty inline stub so generic early boot code can still call it unconditionally.

## Dependencies
With OF support enabled, the header depends on `linux/bug.h`, `linux/io.h`, `linux/types.h`, and `asm/bootinfo.h`. Without OF support, it stays nearly dependency-free apart from the common machine-name helpers declared after the conditional block.

## Integration Points
This header sits at the junction of firmware parsing and MIPS platform identification. Early boot code can use it to initialize the device tree and to publish a human-readable machine name for logs and platform selection logic.

## Risks
The main risk is assuming device-tree services are always present. The stubbed `device_tree_init()` makes build-time portability easy, but code that depends on DT side effects must still honor `CONFIG_USE_OF`.

## Test/Build Signals
Build signals are clear because the header provides both OF and non-OF signatures. Runtime signals would include successful early boot DT parsing on enabled systems and consistent machine-name reporting via the getter/setter pair.
