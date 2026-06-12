# Research: sources/linux/arch/parisc/include/asm/ftrace.h

## Purpose
Architecture header that defines PARISC dynamic function tracing register and trampoline definitions.

## Important APIs/Data Structures
Named structures: `struct ftrace_regs`, `struct dyn_arch_ftrace`. Primary exported declarations: `mcount`, `return_address`, `ftrace_caller`, `ftrace_call_adjust`. Important macros/constants: `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `CC_USING_NOP_MCOUNT`, `ARCH_SUPPORTS_FTRACE_OPS`, `ftrace_return_address`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `__ASSEMBLER__`, `CONFIG_DYNAMIC_FTRACE`.

## Dependencies
Behavior/layout depends on config guards such as `__ASSEMBLER__`, `CONFIG_DYNAMIC_FTRACE`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Configuration splits under `__ASSEMBLER__`, `CONFIG_DYNAMIC_FTRACE` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
