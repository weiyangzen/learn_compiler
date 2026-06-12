# Research: sources/linux/arch/xtensa/platforms/Makefile

**Purpose**
Selects exactly which Xtensa platform subdirectory is built based on the configured board/simulator target.

**Important APIs/Data Structures**
- Conditional `obj-$(CONFIG_XTENSA_PLATFORM_*) += <platform>/` lines for `xt2000`, `iss`, and `xtfpga`.

**Control Flow**
Kbuild descends only into the chosen platform directories. The file is purely declarative.

**Dependencies**
- Xtensa platform config symbols.

**Integration Points**
- Determines which `platform_setup()`, board resources, simulator hooks, and headers become part of the final kernel.

**Risks**
- A mis-set config builds the wrong platform support and leaves the architecture booting with mismatched hardware assumptions.

**Test/Build Signals**
- Build signal: directory selection is the only effect.
- No runtime signal beyond whatever the chosen platform code does.
