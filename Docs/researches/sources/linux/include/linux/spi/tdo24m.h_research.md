# Research: sources/linux/include/linux/spi/tdo24m.h

## Purpose
This header defines model selection platform data for TDO24M/TDO35S SPI display panels.

## Important APIs/data structures
`enum tdo24m_model` distinguishes `TDO24M` and `TDO35S`. `struct tdo24m_platform_data` contains the selected model.

## Control flow
Board code supplies the model to the panel driver, which selects initialization and behavior for the specific display.

## Dependencies
It has no direct dependencies beyond C enum/struct support.

## Integration points
The header connects board display identification to the SPI panel driver.

## Risks
Selecting the wrong model can program an incompatible panel sequence.

## Test/build signals
Build signals are panel and board code compilation. Runtime signals include correct panel initialization and display output for the selected model.
