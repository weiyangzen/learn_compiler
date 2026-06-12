# Research: sources/linux/tools/testing/selftests/kvm/include/loongarch/processor.h

## Purpose
Provides LoongArch guest processor definitions for KVM selftests: register aliases, page-table bits, CSR numbers, CSR accessors, exception state, handler installation, and interrupt toggles.

## Important APIs/data structures
General register aliases for assembler, PTE and CSR bit macros, `read_cpucfg()`, `csr_read()`, `csr_write()`, `struct ex_regs`, `struct handlers`, `loongarch_vcpu_setup()`, descriptor-table initialization, and `vm_install_exception_handler()`.

## Control flow
Guest code reads/writes CSRs through inline assembly, installs exception handlers in a handler table, and toggles interrupt enable using `csrxchg`.

## Dependencies
Includes `ucall_common.h` for guest communication in C mode; assembler mode exposes only register names and layout offsets.

## Integration points
Satisfies `kvm_util.h` arch hooks and supports LoongArch timer/PMU headers.

## Risks
Shared C/assembler layout constants must stay synchronized with `struct ex_regs`. CSR numbers and page-size encodings are architecture ABI.

## Test/build signals
Compile with LoongArch assembler validates instruction syntax; exception and timer tests validate handler offsets and CSR manipulation.
