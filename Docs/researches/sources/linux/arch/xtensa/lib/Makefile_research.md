# Research: sources/linux/arch/xtensa/lib/Makefile

**Purpose**
Selects the Xtensa architecture support library objects that are linked into the kernel image or enabled conditionally.

**Important APIs/Data Structures**
- `lib-y` list for core assembly helpers such as mem*, checksum, shifts, divide/modulo, multiply, and usercopy.
- Conditional additions `strncpy_user.o` and `pci-auto.o`.

**Control Flow**
Kbuild always links the core Xtensa support routines, then adds optional objects if `CONFIG_ARCH_HAS_STRNCPY_FROM_USER` or `CONFIG_PCI` are enabled. The file is declarative and has no runtime path.

**Dependencies**
- Kbuild and config symbols only.

**Integration Points**
- Controls whether the architecture exports software arithmetic, checksum, user access, and PCI enumeration helpers that other Xtensa code assumes exist.

**Risks**
- Dropping an object here can leave unresolved references deep in assembly or board code.
- Conditional inclusion means behavior can change materially across configs with no source changes in callers.

**Test/Build Signals**
- Build signal: object inclusion in `vmlinux` or modules is the sole effect.
- No runtime signal beyond the presence or absence of linked helper symbols.
