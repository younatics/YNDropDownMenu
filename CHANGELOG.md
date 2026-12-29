# Updates
## [v4.1.1](https://github.com/younatics/YNDropDownMenu/releases/tag/4.1.1)
* A menu created with a zero frame and sized by Auto Layout now takes its height from layout, so its labels are no longer pushed to the top edge (#33)
* `changeView(view:at:)` no longer parks the new view behind the menu buttons (#20)
* CocoaPods packaging is removed; install with Swift Package Manager (4.1.0 is the last version on CocoaPods trunk)

## [v4.1.0](https://github.com/younatics/YNDropDownMenu/releases/tag/4.1.0)
* Raise the minimum deployment target to iOS 15.0 (Xcode 26/27 no longer build for iOS 13/14)

## [v4.0.0](https://github.com/younatics/YNDropDownMenu/releases/tag/4.0.0)
* Upgrade to Swift 6.0
* Require iOS 13.0 or later
* Fix Swift Package Manager support
* Add unit tests

## [v3.1.0](https://github.com/younatics/YNDropDownMenu/releases/tag/3.1.0)
* Upgrade for Swift 5.0

## [v3.0.0](https://github.com/younatics/YNDropDownMenu/releases/tag/3.0.0)
* Upgrade for Swift 4.0

## [v2.3.3](https://github.com/younatics/YNDropDownMenu/releases/tag/2.3.3)
* Bug fixed
* Add setBackground Function

## [v2.3.2](https://github.com/younatics/YNDropDownMenu/releases/tag/2.3.2)
* Bug fixed

## [v2.3.1](https://github.com/younatics/YNDropDownMenu/releases/tag/2.3.1)
* Minor UI Update

## [v2.3.0](https://github.com/younatics/YNDropDownMenu/releases/tag/2.3.0)
* Make Framework

## [v2.2.1](https://github.com/younatics/YNDropDownMenu/releases/tag/2.2.1)
* Changed M_PI to double.pi
* Support Upside Down

## [v2.2.0](https://github.com/younatics/YNDropDownMenu/releases/tag/2.2.0)
* Add UITest

## [v2.1.3](https://github.com/younatics/YNDropDownMenu/releases/tag/2.1.3)
* Add more docs

## [v2.1.2](https://github.com/younatics/YNDropDownMenu/releases/tag/2.1.2)
* Add more docs

## [v2.1.1](https://github.com/younatics/YNDropDownMenu/releases/tag/2.1.1)
* Fixed bug [#8](https://github.com/younatics/YNDropDownMenu/issues/8)

## [v2.1.0](https://github.com/younatics/YNDropDownMenu/releases/tag/2.1.0)
* Merged [#7](https://github.com/younatics/YNDropDownMenu/pull/7)

## [v2.0.11](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.11)
* Add `alwaysSelected(at index: Int)` method in `YNDropDownView`
* Add `normalSelected(at index: Int)` method in `YNDropDownView` and `YNDropDownMenu`

## [v2.0.10](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.10)
* Add `changeMenu(title: String, status: YNStatus, at index: Int)` method in `YNDropDownView` and `YNDropDownMenu`
 
## [v2.0.9](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.9)
* Add bottom line for seperator 

## [v2.0.8](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.8)
* Support SPM

## [v2.0.7](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.7)
* Add Cocoapods doc

## [v2.0.6](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.6)
* Swift version changed

## [v2.0.5](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.5)
* Update Podspec
* Directory Changed

## [v2.0.4](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.4)
* Update Podspec

## [v2.0.3](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.3)
* Add apple doc

## [v2.0.2](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.2)
* Update Podspec

## [v2.0.1](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.1)
* Bug fixed [#4](https://github.com/younatics/YNDropDownMenu/issues/4)

## [v2.0.0](https://github.com/younatics/YNDropDownMenu/releases/tag/2.0.0)
* Add `changeView(at index: Int)` function in `YNDropDownMenu`
* Code refactoring
* Bug Fixed
* Deprecated Functions 

## [v1.3.1](https://github.com/younatics/YNDropDownMenu/releases/tag/1.3.1)
* Add `changeMenuTitleAt(index: Int, title: String)` function in `YNDropDownView` and `YNDropDownMenu`

## [v1.3.0](https://github.com/younatics/YNDropDownMenu/releases/tag/1.3.0)
* Add override method `dropDownViewOpened` called when drop down view opened in `YNDropDownView`
* Add override method `dropDownViewClosed` called when drop down view closeed in `YNDropDownView`
* Init method `YNDropDownMenu(frame: frame, YNDropDownViews: [YNDropDownView], dropDownViewTitles: [String])` deprecated in `YNDropDownMenu`
* Add `alwaysSelectedAt(index: index)` function in `YNDropDownMenu`

## [v1.2.3](https://github.com/younatics/YNDropDownMenu/releases/tag/1.2.3)
* Add Image Folder

## [v1.2.2](https://github.com/younatics/YNDropDownMenu/releases/tag/1.2.2)
* Init style added UIView and YNDropDownView

## [v1.2.1](https://github.com/younatics/YNDropDownMenu/releases/tag/1.2.1)
* Customize UIFont

## [v1.2.0](https://github.com/younatics/YNDropDownMenu/releases/tag/1.2.0)
* Inherit YNDropDownView instead of UIView to add views for YNDropDownMenu
* Available to call hideMenu in YNDropDownView
* Support Carthage [#1](https://github.com/younatics/YNDropDownMenu/issues/1)
