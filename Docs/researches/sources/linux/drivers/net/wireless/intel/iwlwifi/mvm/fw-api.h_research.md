# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/fw-api.h

## Purpose

This header is the aggregation point for MVM firmware API definitions. It gives MVM implementation files a single include that pulls in command IDs, notification layouts, firmware command payload structs, flags, and constants from the per-domain `fw/api/*.h` headers.

## Important APIs/Data Structures

- The file defines only the include guard `__fw_api_h__`; it does not declare new runtime objects or functions.
- Included API groups cover TDLS, MAC configuration, offload, context, time events, datapath, PHY, config/system/alive, binding, command headers, coexistence, commands, D3, filtering, LED, MAC, NVM/regulatory, PHY contexts, power, rate scaling, RX, scan, Smart FIFO, station, stats, location, TX, and RFI.
- Consumers use this header to access structs such as MAC context commands, beacon templates, link config commands, location/FTM commands, LED commands, and many notification formats.

## Control Flow

- There is no executable control flow. Compilation enters through the include guard and then includes the firmware API headers in a fixed order.
- The order matters mainly for C type and macro availability to MVM `.c` files; this file deliberately stays as a thin umbrella rather than encoding logic.

## Dependencies

- All dependencies are relative firmware API headers under `sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/fw/api/`.
- The header is consumed by MVM implementation files such as `mac-ctxt.c`, which need many firmware payload types without including each API domain individually.

## Integration Points

- This file is a compile-time integration point between MVM driver code and firmware ABI definitions.
- It prevents source files from depending on a long set of direct firmware API headers and centralizes the list of MVM-visible API domains.
- Changes in any included API header can affect all users of this umbrella include.

## Risks

- Because it is an umbrella header, adding heavy or conflicting includes can widen rebuild impact and expose macro/type collisions across MVM.
- Removing an include may break consumers that rely on transitive availability rather than direct includes.
- The include guard name is short and conventional; accidental reuse elsewhere would be problematic, though unlikely in this tree.

## Test/Build Signals

- Build signal: any MVM file including `fw-api.h` should continue compiling without missing firmware command structs or constants.
- Header hygiene signal: this file should remain free of runtime declarations unless there is a clear reason to make an API globally visible.
- Regression signal: failures in files such as `mac-ctxt.c`, `fw.c`, or FTM code after an API-header change may trace back to this umbrella include list.
