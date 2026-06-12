# Research: sources/linux/arch/xtensa/platforms/xt2000/Makefile

**Purpose**
Builds the single XT2000 platform setup object.

**Important APIs/Data Structures**
- `obj-y = setup.o`.

**Control Flow**
Pure Kbuild declaration; no runtime logic.

**Dependencies**
- XT2000 platform selection in Kbuild/config.

**Integration Points**
- Ensures the XT2000 board support hooks are compiled into the Xtensa kernel when that platform is selected.

**Risks**
- Minimal file; mistakes simply include or omit the only XT2000 platform object.

**Test/Build Signals**
- Build signal: object inclusion only.
- No runtime signal.
