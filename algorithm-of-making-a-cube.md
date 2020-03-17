![well terminologies](https://user-images.githubusercontent.com/51282928/76826037-0642cb80-684e-11ea-9b0c-ebc1edde6a8d.png)

1. Deviation/trajectory well in .ASC file has data about `x`, `y`, and `TVDSS`
2. Well log data in .LAS file has data about `TVDSS`, but has different `TVDSS` from the deviation file.
3. Properties for cube are derived from well log data (e.g. Sv from density log) 
4. The `TVDSS` and the property value are interpolated so that the data has `TVDSS` equal to that deviation file. Use e.g. `grid interpolator`
5. Now each well has information about `x`, `y`, `TVDSS` and the property value, that are ready to be interpolated to 3D cube/volume