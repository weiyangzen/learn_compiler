# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_buffalo_initvals.h

## Purpose

`ar9003_buffalo_initvals.h` provides a Buffalo-specific AR9003 high-power transmit gain initialization table. It is a small static data header with one register table used to program mode-specific TX gain and related per-chain radio values for hardware/board configurations that select the Buffalo high-power profile.

## Important APIs/Data Structures

- Header guard: `INITVALS_9003_BUFFALO_H`.
- Primary table: `static const u32 ar9300Modes_high_power_tx_gain_table_buffalo[][5]`.
- Table columns are `{ address, 5G_HT20, 5G_HT40, 2G_HT40, 2G_HT20 }`.
- The table covers baseband/TX gain addresses around `0x0000a2dc`, `0x0000a500` through `0x0000a63c`, mirrored B/C-chain gain setup addresses, and radio-chain addresses around `0x00016044`, `0x00016444`, and `0x00016844`.

## Control Flow

The file has no functions. Runtime control flow is external:

1. Board or device initialization code selects this Buffalo table.
2. The caller chooses the correct mode column for the active band and channel width.
3. The caller iterates each row and writes the selected value to the row address.

The table itself represents a replacement or override TX gain profile rather than a procedural algorithm.

## Dependencies

- Depends on `u32` being defined by the includer.
- Depends on the shared AR9003 init-table convention for five-column mode tables.
- Depends on external initialization code to include this header and select the Buffalo profile correctly.
- Does not include other headers and does not reference symbolic register names.

## Integration Points

- Integrates with ath9k AR9003 board-specific initialization paths that choose transmit gain tables.
- Mode columns integrate with channel mode selection for 5 GHz HT20, 5 GHz HT40, 2 GHz HT40, and 2 GHz HT20.
- Likely complements broader core, MAC, baseband, radio, and RX gain tables from generic AR9003 init-value headers.

## Risks

- The table is raw hardware data; wrong values can affect transmit power, spectral quality, thermal behavior, and regulatory compliance.
- Its name and contents are board-specific, so accidental use on non-Buffalo hardware could program inappropriate gain curves.
- Many rows resemble generic high-power or high-OB/DB tables with subtle differences; copying between profiles is error-prone.
- Lack of symbolic field names means review cannot easily prove whether each value respects hardware constraints.

## Test/Build Signals

- Build signal: the header compiles when included with `u32` available, and `static const` avoids external symbol conflicts.
- Functional signal: board-selection code should choose this table only for matching Buffalo configurations.
- RF validation should measure 2 GHz and 5 GHz transmit behavior under HT20 and HT40, including power limits and EVM/spectral-mask behavior.
- Regression testing should compare selected register writes against expected Buffalo table rows.
