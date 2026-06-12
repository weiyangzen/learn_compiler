# Research: sources/linux/drivers/acpi/acpica/nsinit.c

**Purpose**
This file performs post-load namespace initialization: deferred package/field setup, `_REG` execution, discovery of `_INI`-containing subtrees, and conditional `_INI` execution for present devices.

**Important APIs/Data Structures**
- `acpi_ns_initialize_objects()`.
- `acpi_ns_initialize_devices(u32 flags)`.
- `acpi_ns_init_one_package(...)`, `acpi_ns_init_one_object(...)`, `acpi_ns_find_ini_methods(...)`, `acpi_ns_init_one_device(...)`.
- Uses `struct acpi_init_walk_info`, `struct acpi_device_walk_info`, and reusable `struct acpi_evaluate_info`.

**Control Flow**
Object initialization walks the whole namespace and counts selected object kinds. It only performs deferred work for bank fields and packages that lack `AOPOBJ_DATA_VALID`, running under the interpreter and deliberately ignoring per-object failures to keep the walk going. Device initialization first marks device/processor/thermal subtrees containing `_INI`, allocates evaluation state, optionally executes root `_INI` and `\_SB._INI`, runs `_REG` methods unless disabled, then walks devices. During the device walk, `_STA` determines whether to run `_INI`, skip only the device, or prune the subtree entirely. A global init handler is called after successful device initialization.

**Dependencies**
Depends on namespace walking, `_STA` execution helpers, evaluation from `nseval.c`, op-region initialization, dispatcher package helpers, and interpreter locking.

**Integration Points**
This file is the bridge between namespace load and operational ACPI runtime state. It affects I/O truncation policy through `acpi_gbl_osi_data`, region setup, and which firmware device methods execute before drivers see the namespace.

**Risks**
Initialization order is important, especially root `_INI`, `\_SB._INI`, and `_REG`. Mis-handling `_STA` semantics could either skip required subtree initialization or execute `_INI` on absent devices.

**Test/Build Signals**
Flags like `ACPI_NO_DEVICE_INIT` and `ACPI_NO_ADDRESS_SPACE_INIT` expose explicit configuration branches. Useful tests include devices with missing `_STA`, present-but-not-functioning combinations, deferred package initialization, and global init handler callbacks.
