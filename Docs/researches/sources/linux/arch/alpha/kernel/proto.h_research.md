# Research: sources/linux/arch/alpha/kernel/proto.h

## Purpose
This header is the internal cross-module contract for `arch/alpha/kernel`. It centralizes forward declarations, machine-specific externs, and small compatibility macros so the Alpha kernel sources can call each other without circular include dependencies.

## Important APIs/Data Structures
The file forward-declares core Alpha types such as `struct pt_regs`, `struct task_struct`, `struct pci_controller`, and `struct pci_bus`. It exposes board and chipset entry points like `cia_init_arch()`, `titan_pci_tbi()`, `setup_smp()`, `SMC93x_Init()`, `SMC669_Init()`, `ptrace_set_bpt()`, `do_sigreturn()`, `do_work_pending()`, and machine-check helpers.

Its only real executable logic is `__alpha_remap_area_pages()`, a static inline helper that builds Alpha page protections and forwards to `ioremap_page_range()`. It also provides convenience volatile pointer typedefs and the `mcheck_expected/taken/extra` abstraction that maps either to SMP per-CPU state or a uniprocessor fallback struct.

## Control Flow
There is almost no standalone control flow in this header. Instead, it defines how control crosses compilation units: setup code calls board init functions declared here, interrupt/trap entry code calls signal and ptrace helpers declared here, and PCI or machine-check code reaches chipset-specific routines through these declarations.

The one inline helper, `__alpha_remap_area_pages()`, derives a `pgprot_t` from Alpha-specific page bits and then calls into the generic VM remap helper.

## Dependencies
The header depends on Linux interrupt, screen, and IO declarations, plus Alpha MMU/page flag definitions visible through surrounding includes. Many of its declarations correspond to assembly entry points or platform-vector implementations defined in neighboring files.

## Integration Points
This file is the directory-level interface boundary. It ties together setup, SMP, signal delivery, ptrace, traps, RTC/time, board-specific Super-I/O initialization, PCI probing, and machine-check reporting. Any Alpha kernel source including `proto.h` is opting into that internal API surface.

## Risks
Because `proto.h` is a central declaration hub, stale prototypes or mismatched signatures can cause subtle ABI problems between C files or between C and assembly. The inline remap helper also hardcodes Alpha page-bit composition, so changes in MMU flags must stay synchronized.

## Test/Build Signals
The primary signals are compile-time: successful type checking and symbol resolution across `arch/alpha/kernel`. The header’s runtime contribution is mostly indirect, except for `__alpha_remap_area_pages()`, which is exercised when Alpha IO mappings are established.
