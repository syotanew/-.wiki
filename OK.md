import 'package:flutter/material.dart';
import 'dart:math';
import 'package:url_launcher/url_launcher.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text('今日のカロリーを計算してみよう！'),
        ),
        body: Center(
          child: DropdownExample(),
        ),
      ),
    );
  }
}

class DropdownExample extends StatefulWidget {
  @override
  _DropdownExampleState createState() => _DropdownExampleState();
}

class _DropdownExampleState extends State<DropdownExample> {
  String? _selectedItem;
  String? _textFieldValue;
  var int_text;
  var total;
  var start = 2000;
  var workCalorie = 300;
  var cleanningCalorie = 250;
  var tvGameCalorie = 70;
  var shoppingCalorie = 240;
  var jobCalorie = 160;
  var bowllingCalorie = 140;
  var volleyballCalorie = 240;
  var tenissCalorie = 420;
  var pinponCalorie = 340;
  var danceCalorie = 300;
  var swimmingCalorie = 360;
  var badmintonCalorie = 400;
  var golfCalorie = 200;
  var traningCalorie = 500;
  var soccerCalorie = 462;
  var rugbyCalorie = 546;
  var buscketCalorie = 396;
  var baseballCalorie = 330;
  var kendo_judoCalorie = 678;
  var skiing_snowboardCalorie = 348;
  var skateCalorie = 462;
  var movie_comicsCalorie = 84;

  List<String> meal = [
    'ミートスパゲティ', 'ハンバーガー', '唐揚げ弁当','冷やし中華','ショコラケーキ',
    'ぶりの照り焼き定食','カツ丼','うな重','しょうが焼き定食','天ぷらそば'
  ];


  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        DropdownButton<String>(
          value: _selectedItem,
          onChanged: (String? newValue) {
            setState(() {
              _selectedItem = newValue!;
            });
          },
          items: <String>[
            '歩く','掃除','ゲーム','買い物','仕事','ボーリング','バレーボール',
            'テニス','卓球','ダンス','水泳','バドミントン','ゴルフ','筋トレ','サッカー',
      'ラグビー','バスケット','野球','剣道・柔道','スキー・スノボー','スケート','動画・マンガ'
          ].map<DropdownMenuItem<String>>((String value) {
            return DropdownMenuItem<String>(
              value: value,
              child: Text(value),
            );
          }).toList(),
        ),
        SizedBox(height: 20),
        TextField(
          onChanged: (value) {
            setState(() {
              _textFieldValue = value;
              int_text = int.parse(value);
            });
          },
        ), // 正しいTextFieldウィジェットを使用する
        ElevatedButton(
          onPressed: () {
            if (_selectedItem == "歩く") {
              total = start + int_text * workCalorie;
            } else if (_selectedItem == "掃除") {
              total = start + int_text * cleanningCalorie;
            } else if (_selectedItem == "ゲーム") {
              total = start + int_text * tvGameCalorie;
            } else if (_selectedItem == "買い物") {
              total = start + int_text * shoppingCalorie;
            } else if (_selectedItem == "仕事") {
              total = start + int_text * jobCalorie;
            } else if (_selectedItem == "ボーリング") {
              total = start + int_text * bowllingCalorie;
            } else if (_selectedItem == "バレーボール") {
              total = start + int_text * volleyballCalorie;
            } else if (_selectedItem == "テニス") {
              total = start + int_text * tenissCalorie;
            } else if (_selectedItem == "卓球") {
              total = start + int_text * pinponCalorie;
            } else if (_selectedItem == "ダンス") {
              total = start + int_text * danceCalorie;
            } else if (_selectedItem == "水泳") {
              total = start + int_text * swimmingCalorie;
            } else if (_selectedItem == "バドミントン") {
              total = start + int_text * badmintonCalorie;
            } else if (_selectedItem == "ゴルフ") {
              total = start + int_text * golfCalorie;
            } else if (_selectedItem == "筋トレ") {
              total = start + int_text * traningCalorie;
            } else if (_selectedItem == "サッカー") {
              total = start + int_text * soccerCalorie;
            } else if (_selectedItem == "ラグビー") {
              total = start + int_text * rugbyCalorie;
            } else if (_selectedItem == "バスケット") {
              total = start + int_text * buscketCalorie;
            } else if (_selectedItem == "野球") {
              total = start + int_text * baseballCalorie;
            } else if (_selectedItem == "剣道・柔道") {
              total = start + int_text * kendo_judoCalorie;
            } else if (_selectedItem == "スキー・スノボー") {
              total = start + int_text * skiing_snowboardCalorie;
            } else if (_selectedItem == "スケート") {
              total = start + int_text * skateCalorie;
            } else if (_selectedItem == "動画・マンガ") {
              total = start + int_text * movie_comicsCalorie;
            }
            var recommendedMeals = [];
            var recommendedLinks = [];
            Random random = Random();
            for (int i=0;i<5;i++){
              int randomIndex = random.nextInt(meal.length);
              String randomElement = meal[randomIndex];
              recommendedMeals.add(randomElement);
              if(randomElement == "ミートスパゲティ"){
                recommendedLinks.add("https://www.kurashiru.com/recipes/001e1368-3d79-48ea-b9de-45dfb28d3dbf");
              }else if(randomElement == "ハンバーガー"){
                recommendedLinks.add("https://tabelog.com/tokyo/A1303/A130301/13054359/");
              }else if(randomElement == "唐揚げ弁当"){
                recommendedLinks.add("https://cookpad.com/recipe/7562018");
              }else if(randomElement == "冷やし中華"){
                recommendedLinks.add("https://shop.kawakyo.co.jp/c/jukuseinamamen/hiyasi/7313");
              }else if(randomElement == "ショコラケーキ"){
                recommendedLinks.add("https://okuru-gift.jp/products/detail/9665");
              }else if(randomElement == "ぶりの照り焼き定食"){
                recommendedLinks.add("https://sarah30.com/menus/1013219");
              }else if(randomElement == "カツ丼"){
                recommendedLinks.add("https://cookpad.com/recipe/3896776");
              }else if(randomElement == "うな重"){
                recommendedLinks.add("https://www.instagram.com/unaginobori.shibuya/");
              }else if(randomElement == "しょうが焼き定食"){
                recommendedLinks.add("https://oceans-nadia.com/user/259228/recipe/430993");
              }else if(randomElement == "天ぷらそば"){
                recommendedLinks.add("https://www.kurashiru.com/recipes/8aead3ed-609a-494f-91fd-450179f847c5");
              }
            }
            setState(() {
              showDialog(
                context: context,
                builder: (BuildContext context) {
                  return AlertDialog(
                    title: Text('おすすめの食事とリンク'),
                    content: Column(
                      mainAxisSize: MainAxisSize.min,
                      children: List.generate(recommendedMeals.length, (index) {
                        return ListTile(
                          title: Text(recommendedMeals[index]),
                          onTap: () {
                            _launchURL(recommendedLinks[index]);
                          },
                        );
                      }),
                    ),
                    actions: [
                      TextButton(
                        onPressed: () {
                          Navigator.of(context).pop();
                        },
                        child: Text('閉じる'),
                      ),
                    ],
                  );
                },
              );
            });
          },
          child: Text('カロリー計算する'),
        ),
      ],
    );
  }

  // リンクを開く関数
  void _launchURL(String url) async {
    if (await canLaunch(url)) {
      await launch(url);
    } else {
      throw 'Could not launch $url';
    }
  }
}
