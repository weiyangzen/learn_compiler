# Research: sources/linux/arch/x86/include/asm/intel_punit_ipc.h

## Purpose
Defines Intel P-Unit IPC command encodings and declares the interface used to send BIOS/GTD/ISPD style IPC commands to the platform microcontroller.

## Important APIs/Data Structures
- Exported or inline routines: `intel_punit_ipc_command`
- Important macros/constants: `_ASM_X86_INTEL_PUNIT_IPC_H_`, `IPC_TYPE_OFFSET`, `IPC_PUNIT_BIOS_CMD_BASE`, `IPC_PUNIT_GTD_CMD_BASE`, `IPC_PUNIT_ISPD_CMD_BASE`, `IPC_PUNIT_CMD_TYPE_MASK`, `IPC_PUNIT_BIOS_ZERO`, `IPC_PUNIT_BIOS_VR_INTERFACE`, `IPC_PUNIT_BIOS_READ_PCS`, `IPC_PUNIT_BIOS_WRITE_PCS`, `IPC_PUNIT_BIOS_READ_PCU_CONFIG`, `IPC_PUNIT_BIOS_WRITE_PCU_CONFIG` (plus 45 more in the file)

## Control Flow
Callers compose command families and opcodes from the constants here, then issue a transaction through `intel_punit_ipc_command()` with optional payload words.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 95 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by Intel platform-control and telemetry code that must talk to the P-Unit firmware to read/write power, telemetry, or policy state.

## Risks
These commands target platform firmware directly. Wrong opcodes or subcommands can misconfigure power management or telemetry blocks without type-system protection.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
