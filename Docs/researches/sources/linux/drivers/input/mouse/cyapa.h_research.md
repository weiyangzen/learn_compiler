# Research: sources/linux/drivers/input/mouse/cyapa.h

## Purpose
`cyapa.h` defines the shared protocol constants, command layouts, state machines, operation tables, command synchronization state, and main device structure for the Cypress APA trackpad driver family.

## Important APIs/Data Structures
- Generation constants `CYAPA_GEN3`, `CYAPA_GEN5`, and `CYAPA_GEN6` classify supported firmware protocols.
- Register, bootloader, PIP, power-mode, and response-validation macros define the command formats used by `cyapa.c` and generation-specific files.
- `enum cyapa_pm_stage` and `enum cyapa_state` model PM transitions and detected device modes.
- `struct cyapa_dev_ops` is the polymorphic generation interface for firmware, state parsing, IRQ, command sorting, power, calibration, and proximity operations.
- `struct cyapa_pip_cmd_states` stores command locks, completions, IRQ command buffers, response sorting hooks, and PM-stage tracking.
- `struct cyapa` is the main per-device object with bus, input, regulator, PM, identity, geometry, generation, synchronization, and ops fields.
- Function prototypes expose common bus, PIP, firmware, and helper routines to the generation modules.

## Control Flow
The header itself contains no executable control flow, but it defines the callback-based dispatch used by `cyapa.c`: after detection, `cyapa->ops` points to generation-specific operations, and the core calls those callbacks for initialization, IRQ handling, firmware update, calibration, and power-mode changes.

## Dependencies
The header includes `<linux/firmware.h>` and assumes kernel types for I2C, input, regulators, mutexes, completions, atomics, devices, and firmware are available through compilation units that include it. Its extern declarations require the companion generation objects listed in the Makefile.

## Integration Points
`cyapa.c` and the generation-specific implementation files share this header as their contract. The PIP helper prototypes connect Gen5/Gen6 code with common command transport. The `cyapa_dev_ops` externs are the bridge from core detection to `cyapa_gen3_ops`, `cyapa_gen5_ops`, and `cyapa_gen6_ops`.

## Risks
Many constants represent hardware-visible register layouts; mismatches can break bootloader detection, command responses, power state, or firmware updates. `struct cyapa` is broad and shared, so semantic changes must be coordinated across all generation modules. Command synchronization fields must match IRQ and polling command paths.

## Test/Build Signals
Build success of the full `cyapatp` composite object is the first signal that this contract is consistent. Runtime signals include correct generation detection, valid PIP command responses, working PM transitions, firmware update paths, and MT input reporting across Gen3, Gen5, and Gen6 devices.
