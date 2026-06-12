# Research: sources/linux/arch/xtensa/platforms/iss/Makefile

**Purpose**
Declares the Instruction Set Simulator platform objects and optional simulator peripherals.

**Important APIs/Data Structures**
- Always builds `setup.o` and conditionally adds `console.o`, `network.o`, and `simdisk.o` for `CONFIG_TTY`, `CONFIG_NET`, and `CONFIG_BLK_DEV_SIMDISK`.

**Control Flow**
Kbuild always includes basic ISS platform setup, then adds simulator-backed serial, network, or block device support based on generic kernel feature toggles.

**Dependencies**
- Kbuild plus generic feature config symbols.

**Integration Points**
- Controls whether the ISS platform exposes host-backed TTY, tuntap networking, and simdisk devices in addition to reboot/argv handling.

**Risks**
- ISS kernels can look much more or less capable depending on generic subsystem configs, not just platform configs.
- Missing optional objects can resemble simulator failures even when it is only a build-selection issue.

**Test/Build Signals**
- Build signal: object inclusion is the entire behavior.
- No direct runtime signal beyond device availability.
