# Research: sources/linux/scripts/kconfig/qconf.h

## Purpose
`qconf.h` declares the Qt class structure for the Kconfig graphical frontend.

## Important APIs/Data Structures
It declares column, list-mode, and option-mode enums plus `ConfigSettings`, `ConfigList`, `ConfigItem`, `ConfigItemDelegate`, `ConfigInfoView`, `ConfigSearchWindow`, and `ConfigMainWindow`. Signals connect menu selection, item selection, focus, debug display, and show-name state. Static icon fields and static list/action registries coordinate all active views.

## Control Flow
The header defines constructors, slots, signals, and event overrides but no substantial implementation. Runtime flow is driven by Qt's signal/slot dispatch into methods implemented in `qconf.cc`.

## Dependencies
It includes Qt widget classes and `expr.h` for Kconfig expression types. It forward-references Kconfig `struct menu` and `struct symbol` through included backend headers in implementation.

## Integration Points
`qconf.cc` implements these declarations; Qt moc consumes the `Q_OBJECT` classes. Kbuild must run moc with the Qt version discovered by `qconf-cfg.sh`.

## Risks
Changing class members affects Qt moc output and serialized settings expectations. `ConfigItem` stores raw Kconfig menu pointers, so the menu tree lifetime must exceed all Qt items.

## Test/Build Signals
Successful moc generation and C++ compilation validate declarations. GUI execution validates signals and slots are connected correctly.
