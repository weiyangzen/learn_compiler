# Research: sources/linux/arch/alpha/kernel/pc873xx.h

## Purpose
This header defines the register numbers, model identifiers, and public function prototypes for the PC873xx Super I/O helper code.

## Important APIs/Data Structures
- Register constants `REG_FER`, `REG_FAR`, `REG_PTR`, `REG_FCR`, `REG_PCR`, `REG_KRR`, `REG_PMC`, `REG_TUP`, `REG_SID`, `REG_ASC`, and `REG_IRC`.
- Model constants `PC87303`, `PC87306`, `PC87312`, `PC87332`, `PC87334`.
- Public prototypes for `pc873xx_probe()`, `pc873xx_get_base()`, `pc873xx_get_model()`, `pc873xx_enable_epp19()`, and `pc873xx_enable_ide()`.

## Control Flow
There is no executable flow in the header. It exists to let platform code and `pc873xx.c` agree on configuration-register numbering, model IDs, and helper signatures.

## Dependencies
- Standalone local header with a normal include guard.
- Consumed directly by `pc873xx.c` and any Alpha platform setup files that call the helper APIs.

## Integration Points
- Defines the contract for the PC873xx probe/configuration utility layer.
- Register constants are used by `pc873xx.c` to interpret SID and modify function-enable registers.

## Risks
- Header/model constants include `PC87312`, but the current probe implementation in `pc873xx.c` does not identify that model, so consumers must not assume all constants are actively recognized.
- Any mismatch between these constants and the hardware programming model would misconfigure the Super I/O block.

## Test/Build Signals
- Build signals: include guard and prototypes help catch signature drift at compile time.
- Runtime signals are indirect through `pc873xx.c` behavior.
- No tests are present in the header.
